# k3s 배포 파이프라인 구축 트러블슈팅

> **관련 PR:** [#26](https://github.com/kweonsikyung/DaenggleJeju/pull/26), [#28](https://github.com/kweonsikyung/DaenggleJeju/pull/28), [#29](https://github.com/kweonsikyung/DaenggleJeju/pull/29), [#31](https://github.com/kweonsikyung/DaenggleJeju/pull/31), [#33](https://github.com/kweonsikyung/DaenggleJeju/pull/33) | **작업일:** 2026-05-25 ~ 2026-05-26

---

## 들어가며

처음 k3s에 배포를 시도했을 때 파이프라인이 한 번에 통과하리라 기대했어요. 하지만 현실은 달랐어요. GHCR 인증 오류, SSH 타임아웃, kubectl 권한 오류까지 — 세 단계에서 각각 다른 이유로 막혔어요.

이 글은 각 오류를 만나고, 원인을 추적하고, 해결하기까지의 과정을 기록해요. 단순히 "이 명령어를 실행하세요"가 아니라, 왜 이런 오류가 났는지를 이해하면서 넘어갈 수 있도록 써요.

전체 배포 파이프라인은 이렇게 생겼어요.

```
develop 브랜치 push
       ↓
GitHub Actions
  1. Docker 이미지 빌드
  2. ghcr.io 에 push
       ↓
  3. SCP로 k8s 매니페스트 서버 전송
  4. SSH로 kubectl apply
       ↓
k3s 클러스터에 배포 완료
```

세 단계에서 전부 막혔어요. 하나씩 볼게요.

---

## 문제 1. GHCR push 실패 — `permission_denied: write_package`

### 에러

```
#27 ERROR: failed to push ghcr.io/kweonsikyung/daengglejeju:latest: denied: permission_denied: write_package
ERROR: failed to build: failed to solve: failed to push ghcr.io/kweonsikyung/daengglejeju:latest: denied: permission_denied: write_package
```

### 왜 생겼나요?

GHCR(GitHub Container Registry)에 이미지를 push할 때 인증 토큰으로 `GITHUB_TOKEN`을 쓰고 있었어요.

`GITHUB_TOKEN`은  GitHub Actions가 워크플로우 실행 시 자동으로 발급해주는 단기 토큰으로, 레포지토리 코드 읽기/쓰기 같은 작업엔 잘 동작해요. 그런데 **처음으로 GHCR 패키지를 생성하는 상황**에서는 `GITHUB_TOKEN`의 `write_package` 권한이 제대로 동작하지 않는 케이스가 있어요.

워크플로우에 `packages: write` 권한을 명시해도, 잡 레벨에서도 동일하게 지정해도 계속 실패했어요. GitHub Actions 설정에서 "Read and write permissions"로 바꿔도 마찬가지였어요.

```yaml
# 이렇게 해도 안 됐어요
permissions:
  contents: read
  packages: write
```

### 어떻게 해결했나요?

**PAT(Personal Access Token)** 으로 전환했어요. PAT은 GitHub 계정에서 직접 발급하는 토큰으로, `write:packages` 스코프를 명시적으로 부여할 수 있어요.

```
GitHub → Settings → Developer Settings → Personal access tokens (classic)
→ write:packages 스코프 체크 → 생성
→ 레포 Settings → Secrets → GHCR_TOKEN 으로 등록
```

로그인 방식도 CLI에서 docker/login-action@v3으로 바꿨어요.

CLI로 `docker login`을 하면 현재 Docker 컨텍스트에만 인증 정보가 저장되는데, `docker/build-push-action`이 내부적으로 buildx 빌더를 새로 생성하면 그 컨텍스트는 별개라서 인증 정보가 전달되지 않을 수 있어요. `docker/login-action`은 이 문제를 알고 있고, buildx 컨텍스트에도 인증 정보가 전파되도록 처리해줘요.

```yaml
# 수정 전 — CLI 로그인
- name: Log in to GitHub Container Registry
  run: echo "${{ secrets.GITHUB_TOKEN }}" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin

# 수정 후 — action 로그인 + PAT
- name: Log in to GitHub Container Registry
  uses: docker/login-action@v3
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GHCR_TOKEN }}
```

추가로 `build-push-action@v5`는 buildx를 필요로 하는데 이전 워크플로우에는 `setup-buildx-action`이 빠져 있었어요. `setup-buildx-action@v3`을 추가하고 `build-push-action@v6`으로 올렸어요.

```yaml
- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3

- name: Build and push Docker image
  uses: docker/build-push-action@v6
  with:
    context: .
    file: ./infra/Dockerfile
    push: true
    platforms: linux/amd64
    tags: |
      ${{ env.IMAGE_NAME }}:latest
      ${{ env.IMAGE_NAME }}:${{ github.sha }}
```

---

## 문제 2. SCP 타임아웃 — `dial tcp ***:22: i/o timeout`

### 에러

```
drone-scp version: v1.6.14
tar all files into /tmp/rUSsbToVcV.tar.gz
remote server os type is unix
scp file to server.
2026/05/25 18:31:14 error copy file to dest: ***, error message: dial tcp ***:22: i/o timeout
drone-scp error: error copy file to dest: ***, error message: dial tcp ***:22: i/o timeout
```

### 왜 생겼나요?

`i/o timeout`은 TCP 연결 자체가 안 된다는 뜻으로, 포트가 닫혀 있거나 방화벽이 패킷을 드롭하고 있는 거예요. 원인을 하나씩 점검했어요.

**1) AWS 보안 그룹** — SSH(22번) 인바운드 규칙 확인. `0.0.0.0/0`으로 이미 열려 있었어요. 문제 아님.
**2) 서버 방화벽(ufw)** — 서버에서 `sudo ufw status` 실행. `Status: inactive`. 문제 아님.
**3) K3S_HOST 값** — 여기서 발견했어요. `K3S_HOST` 시크릿에 `43.202.44.108`이 등록돼 있었는데, **실제 인스턴스의 퍼블릭 IP는 `54.180.233.245`** 였어요.

EC2 인스턴스를 재시작하면 퍼블릭 IP가 바뀌는데, 시크릿에는 이전 퍼블릭 IP인 43.202.44.108이 그대로 등록돼 있었고 실제 IP는 54.180.233.245로 바뀌어 있었어요.
GitHub Actions 러너는 AWS VPC 외부에서 접속하기 때문에 퍼블릭 IP를 써야 하는데, IP가 바뀐 걸 모르고 있으면 이렇게 타임아웃으로 나타나요.

> AWS EC2 인스턴스를 보면 IP가 두 개 있어요.
> GitHub Actions 러너는 AWS VPC 외부에서 접속하기 때문에 퍼블릭 IP를 써야 해요. 프라이빗 IP나 잘못된 퍼블릭 IP를 넣으면 패킷이 아무 데도 도달하지 못하고 타임아웃이 나요.
> | 구분 | IP | 접근 범위 |
> |------|-----|---------|
> | 프라이빗 IPv4 | 172.31.13.101 | VPC 내부에서만 |
> | 퍼블릭 IPv4 | 54.180.233.245 | 외부 인터넷에서 |

### 어떻게 해결했나요?

EC2 콘솔 → 인스턴스 → 네트워크 탭에서 **Public IPv4 address** 확인하고 `K3S_HOST`를 올바른 값으로 수정했어요.

```bash
echo "54.180.233.245" | gh secret set K3S_HOST
```

---

## 문제 3. kubectl 권한 오류 — `permission denied: /etc/rancher/k3s/k3s.yaml`

### 에러

```
time="..." level=warning msg="Unable to read /etc/rancher/k3s/k3s.yaml, 
please start server with --write-kubeconfig-mode or --write-kubeconfig-group 
to modify kube config permissions"
error: error loading config file "/etc/rancher/k3s/k3s.yaml": 
open /etc/rancher/k3s/k3s.yaml: permission denied
```

### 왜 생겼나요?

SSH 연결은 됐는데 kubectl 명령어를 실행하자 권한 오류가 났어요.
k3s는 설치될 때 클러스터 접근 설정 파일(kubeconfig)을 `/etc/rancher/k3s/k3s.yaml`에 저장하는데, 이 파일에는 클러스터 API 서버 주소, 인증서, 토큰 같은 민감한 정보가 들어 있어서 기본 권한이 `600(root만 읽기)`으로 설정돼요.

```bash
ubuntu@server:~$ ls -la /etc/rancher/k3s/k3s.yaml
-rw------- 1 root root 2969 ...  /etc/rancher/k3s/k3s.yaml
```

GitHub Actions는 SSH로 `ubuntu` 유저로 접속해요. `ubuntu`는 root가 아니라서 이 파일을 읽을 수 없어요. `kubectl`은 실행 시 이 파일을 읽어서 클러스터에 연결하려고 하는데, 읽기 실패 → 연결 불가 → 모든 명령어가 실패하는 흐름이에요.

### 어떻게 해결했나요?

파일 권한을 `644`로 바꿔서 `ubuntu` 유저도 읽을 수 있게 했어요.

```bash
sudo chmod 644 /etc/rancher/k3s/k3s.yaml
```

`644`는 owner(root)는 읽기/쓰기, group과 others는 읽기만 가능한 권한이에요. 민감한 정보가 담겨 있어서 쓰기 권한은 root에게만 유지하는 게 맞아요.

k3s 공식 문서에서 제안하는 방법이기도 해요. 아니면 k3s 시작 옵션에 `--write-kubeconfig-mode 644`를 넣어도 돼요.

---

## 마치며

세 문제를 정리하면 이래요.

| 단계 | 오류 | 원인 | 해결 |
|------|------|------|------|
| GHCR push | `permission_denied: write_package` | 새 패키지 생성 시 GITHUB_TOKEN 제한 | PAT(GHCR_TOKEN)으로 전환 |
| SCP | `dial tcp: i/o timeout` | K3S_HOST에 잘못된 IP(프라이빗 IP) 등록 | 올바른 퍼블릭 IP로 수정 |
| SSH kubectl | `permission denied: k3s.yaml` | ubuntu 유저의 kubeconfig 읽기 권한 없음 | `chmod 644` |

각 오류가 완전히 다른 레이어에서 발생했어요. 네트워크, 인증, 파일 권한 — 하나씩 터지면서 파이프라인의 각 단계가 어떻게 맞물려 돌아가는지 직접 이해하게 됐어요.
특히 이번 트러블슈팅을 거치면서 SSH, EC2 네트워크 구조, 보안 설정을 다시 찬찬히 읽어보는 계기가 됐어요.

답을 알고 있어도 매번 새로운 트러블이 생기는 것 같아요. 여러분은 어떻게 디버깅하시는지 궁금해요. 비슷한 경험이 있으시면 언제든지 나눠주세요. 감사합니다 :)