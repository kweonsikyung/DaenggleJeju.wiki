# CI 빌드 캐시 적용기 — Next.js 캐시와 Docker BuildKit으로 빌드 시간 줄이기

> PR: #55 / Issue: #54

---

## 왜 이 작업을 하게 됐나요?

DaenggleJeju는 pnpm 모노레포에 Next.js 15 App Router 기반의 웹 앱, 컴포넌트 라이브러리(`daenggle-ui`), 훅 라이브러리(`daenggle-hooks`)를 함께 관리하고 있어요.

`develop` 브랜치에 푸시할 때마다 두 가지 파이프라인이 실행돼요.

1. **CI** (`ci.yml`) — lint, typecheck, build
2. **배포** (`deploy.yml`) — Docker 이미지 빌드 후 GHCR에 푸시

문제는 두 파이프라인 모두 매 실행마다 **처음부터 다시 빌드**한다는 거예요. 코드 한 줄 바꿔도 Next.js가 전체 페이지를 다시 컴파일하고, Docker는 변경된 레이어가 없는데도 `deps` 스테이지부터 다시 쌓아요. 지금은 CI 결과까지 90초였지만, 프로젝트를 확장할 수록 더 느려지고 답답해질게 뻔했어요 🤔

---

## 어떤 문제가 있었나요?

### 문제 1. Next.js 빌드가 매번 클린 빌드

**왜 생겼나요?**

GitHub Actions의 러너는 매 실행마다 새 환경에서 시작해요. `.next/cache`가 저장되지 않으니 Next.js의 증분 컴파일(incremental compilation)이 전혀 작동하지 않았어요. Next.js는 이전 빌드 결과를 `.next/cache`에 저장해두고 변경된 파일만 다시 컴파일하는데, 이 폴더가 매번 사라지니 항상 전체를 다시 빌드하는 거예요.

**어떻게 해결했나요?**

`actions/cache@v4`로 `.next/cache`를 GitHub Actions Cache에 저장하도록 했어요. 캐시 키는 `pnpm-lock.yaml`과 `apps/web/src/**` 해시를 조합해서 만들어요.

```yaml
- name: Cache Next.js build
  uses: actions/cache@v4
  with:
    path: apps/web/.next/cache
    key: ${{ runner.os }}-nextjs-${{ hashFiles('pnpm-lock.yaml') }}-${{ hashFiles('apps/web/src/**') }}
    restore-keys: |
      ${{ runner.os }}-nextjs-${{ hashFiles('pnpm-lock.yaml') }}-
      ${{ runner.os }}-nextjs-
```

`restore-keys`를 두 단계로 둔 이유가 있어요. 정확한 키로 캐시 히트가 없을 때, `pnpm-lock.yaml` 해시만 일치하는 가장 최근 캐시라도 가져와서 Next.js가 부분적으로 재사용할 수 있게 하려는 거예요.

처음에는 src/** 대신 전체 파일 해시를 키로 썼는데, 관련 없는 파일 변경에도 캐시 미스가 나서 실질적인 효과가 없었어요. 소스 변경 감지는 apps/web/src/**로 범위를 좁히고, 의존성 변경은 pnpm-lock.yaml로 따로 잡는 구조로 바꾸고 나서야 캐시 히트율이 올라갔어요.

---

### 문제 2. Docker 빌드가 레이어 캐시 없이 매번 전체 빌드

**왜 생겼나요?**

`deploy.yml`의 Docker 빌드 단계에 `cache-from` / `cache-to` 설정이 없었어요. Docker BuildKit은 레이어 단위로 캐싱하는 기능이 있는데, 어디에도 캐시를 저장하거나 가져오라는 지시가 없으니 매번 `deps` → `builder` → `runner` 스테이지를 처음부터 실행한 거예요.

특히 `deps` 스테이지에서 `pnpm install`을 실행하는데, 의존성이 바뀌지 않았어도 매번 다시 설치하고 있었어요.

**어떻게 해결했나요?**

`docker/build-push-action`에 `cache-from`과 `cache-to`를 추가해서 GitHub Actions Cache를 Docker 레이어 캐시 저장소로 사용하도록 했어요.

```yaml
- name: Build and push Docker image
  uses: docker/build-push-action@v6
  with:
    # ... 기존 설정 ...
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

`mode=max`는 중간 스테이지(`deps`, `builder`)의 레이어까지 전부 캐싱하는 옵션이에요. `mode=min`은 최종 이미지 레이어만 저장하는데, 멀티 스테이지 빌드에서는 `max`가 훨씬 효과적이에요.

그리고 GHA 캐시 백엔드에 쓰기 권한이 필요해서 잡 레벨에 `actions: write`도 추가했어요.

```yaml
permissions:
  contents: read
  packages: write
  actions: write   # GHA 캐시 저장에 필요
```

---

## 캐시 무효화는 어떻게 되나요?

캐시가 영구히 쌓이면 오히려 문제가 돼요. 잘못된 캐시가 재사용되면 빌드 결과가 달라질 수 있거든요.

**Next.js 캐시**는 `pnpm-lock.yaml`이나 `apps/web/src/**` 파일이 바뀌면 키가 달라지면서 자동으로 무효화돼요. 의존성 업데이트나 소스 변경이 있으면 항상 새 캐시를 씀을 보장해요.

**Docker 레이어 캐시**는 `Dockerfile`의 각 레이어가 변경되면 그 이후 레이어가 무효화돼요. `COPY package.json pnpm-lock.yaml` 레이어가 바뀌면 `pnpm install`부터 다시 실행해요. Docker의 레이어 캐시 무효화 규칙이 그대로 적용되는 거예요.

---

## 실제로 얼마나 빨라졌나요?

GitHub Actions 실행 기록에서 단계별 소요 시간을 직접 측정했어요.

### CI (`ci.yml`) — Next.js 빌드 캐시

| 단계 | 캐시 적용 전 | 캐시 미스(첫 실행) | 캐시 히트 |
|---|---|---|---|
| `pnpm build` | 54s | 54s | **39s** |
| 전체 CI 잡 | ~91s | ~91s | **~74s** |

소스 변경 없이 재실행했을 때 `pnpm build` 단계가 54s → 39s로 **28% 단축**됐어요. 전체 잡 기준으로는 약 17s 빨라졌어요.

첫 실행은 캐시를 저장하는 단계라 기존과 동일하게 걸려요. 두 번째 실행부터 효과가 나타나요.

### 배포 (`deploy.yml`) — Docker BuildKit 캐시

Docker 캐시는 PR이 develop에 머지된 이후 두 번째 배포 실행부터 효과가 나타나요. deps 스테이지(pnpm install)와 builder 스테이지(Next.js 빌드)의 레이어가 변경되지 않은 경우 그대로 재사용돼요. 아직 충분한 샘플을 쌓지 못해서 수치는 추후 모니터링 후 업데이트할 예정이에요.

---

## 이 경험에서 배운 것

CI 캐시는 "한 번 설정하면 끝"이 아니에요. 캐시 키 설계가 잘못되면 오히려 독이 돼요.

- 키가 너무 넓으면 → 잘못된 캐시 재사용으로 빌드 결과가 달라질 수 있어요
- 키가 너무 좁으면 → 매번 캐시 미스가 나서 의미가 없어요

이번에 직접 그 균형을 찾는 과정을 거쳤어요. 처음 설정한 키로는 캐시 히트가 거의 안 났고, 범위를 좁히고 `restore-keys` 폴백 전략을 다듬으면서 실질적인 효과가 나오는 지점을 찾았어요. 결국 "의존성이나 소스가 바뀌지 않은 경우에만 재사용"이라는 기준이 지금 프로젝트에 맞는 균형점이었어요.

Docker 쪽에서는 멀티 스테이지 빌드와 `mode=max`의 조합이 핵심이었어요. 레이어를 잘 나눠두면 변경이 없는 스테이지는 완전히 건너뛸 수 있거든요. 흥미로웠던 건, 원래 이미지 사이즈를 줄이려고 스테이지를 나눴는데 그게 빌드 캐시 효율에도 그대로 도움이 됐다는 점이에요. 좋은 설계가 여러 방향으로 이득이 된다는 걸 다시 확인한 순간이었어요.

---

## 마무리
이번에는 Next.js 빌드 캐시와 Docker BuildKit 레이어 캐시 적용을 통해 CI/CD 파이프라인 빌드 시간을 줄여봤어요. 이번 기회로 CI 모니터링을 지속적으로 해보려고 해요.

언제든지 CI, 빌드 캐시에 대한 피드백 혹은 이야기는 환영합니다 =)