# daenggle-ui 빌드 파이프라인 정상화 — 트랜스파일링과 번들링 완전히 이해하기

> **관련 PR:** [#13](https://github.com/kweonsikyung/DaenggleJeju/pull/13) | **작업일:** 2026-05-25

---

## 들어가며

`pnpm publish`를 하면 패키지가 npm에 올라가겠지, 라고 생각했는데 막상 외부에서 설치하면 `Cannot find module 'daenggle-ui'`가 뜨는 상황이었어요.

로컬에서는 멀쩡히 동작하고, 스토리북도 잘 뜨고, 앱도 잘 빌드돼요. 그런데 왜 패키지로 배포하면 안 될까요? 이 질문을 따라가다 보니 트랜스파일링과 번들링의 동작 방식을 처음부터 다시 이해하게 됐어요.

이 글은 그 과정을 기록한 트러블슈팅 노트예요.

---

## 트랜스파일링과 번들링이 뭔가요?

본론에 들어가기 전에 개념을 짚고 가요.

### 트랜스파일링 (Transpiling)

트랜스파일링은 **한 언어를 같은 추상화 수준의 다른 언어로 변환**하는 과정이에요. 프론트엔드에서는 주로 이런 변환을 해요.

- TypeScript → JavaScript
- JSX → `React.createElement(...)` 또는 `jsx(...)` 호출
- 최신 JS 문법(ES2022) → 구버전 브라우저가 이해할 수 있는 문법

중요한 건 이 변환을 **누가 하냐**는 거예요. Next.js는 SWC로, esbuild는 자체 엔진으로, tsc는 TypeScript 컴파일러로 트랜스파일해요. 같은 소스를 처리해도 설정에 따라 결과물이 달라질 수 있어요.

### 번들링 (Bundling)

번들링은 **여러 개의 파일을 하나(또는 몇 개)의 파일로 합치는** 과정이에요. `import`로 연결된 수백 개의 파일을 브라우저가 한 번에 내려받을 수 있도록 정리해 줘요.

번들러는 트리쉐이킹도 해요. 코드에서 실제로 사용하는 부분만 최종 번들에 포함시키고 나머지는 버려요. `import { Button } from 'daenggle-ui'`만 했는데 `NavBar`, `Chip`까지 전부 번들에 들어간다면 낭비겠죠.

이 프로젝트에서는 **tsup**이 번들러 역할을 해요. tsup은 내부적으로 esbuild를 사용해서 빠르게 번들링하고, TypeScript 선언 파일(`.d.ts`)도 생성해 줘요.

---

## 문제의 발단 — "로컬에서는 되는데?"

`daenggle-ui`의 `package.json`을 보면 이런 설정이 있었어요.

```json
"main": "./src/index.ts",
"exports": {
  ".": { "import": "./src/index.ts" }
},
"files": ["dist"]
```

뭔가 이상하지 않나요? `files`는 `dist/`만 배포하겠다고 하는데, 진입점(`exports`)은 `src/`를 가리키고 있어요. 배포된 패키지에 `src/`는 없으니 설치하면 바로 터지는 구조예요.

그런데 로컬에서는 멀쩡히 동작했어요. 이유는 `apps/web/next.config.js`에 있었어요.

```js
const nextConfig = {
  transpilePackages: ["daenggle-ui"],  // ← 이것 때문이었어요
}
```

`transpilePackages` 옵션이 있으면 Next.js가 `node_modules` 대신 **패키지의 소스 파일을 직접 읽어서 트랜스파일**해요. 즉, `exports`가 `src/`를 가리켜도 Next.js가 알아서 처리해 주는 거예요.

이 옵션 하나가 모든 문제를 덮고 있었어요. 발견이 늦어진 이유였고요.

---

## 본격적인 삽질의 시작

`dist/` 기반으로 전환하는 과정에서 문제가 하나씩 터졌어요.

### 문제 1 — 타입 선언 파일이 없다

```ts
// tsup.config.ts — 이전 상태
export default defineConfig({
  dts: false,  // 타입 선언 파일을 생성하지 않음
})
```

`dts: false`였어요. `exports`가 `src/index.ts`를 가리킬 때는 TypeScript가 소스 파일에서 직접 타입을 읽으니까 `.d.ts`가 없어도 됐어요. 하지만 `dist/`로 전환하면 `.d.ts`가 없으니 외부에서 타입이 완전히 사라져요.

**해결:** `dts: true`로 변경했어요. tsup은 CJS용 `index.d.ts`와 ESM용 `index.d.mts` 두 개를 자동으로 만들어줘요.

---

### 문제 2 — `"use client"` 지시어가 두 번 찍힌다

빌드 결과물을 열어보니 이런 모습이었어요.

```js
// dist/atoms/NavBar/NavBar.mjs
"use client";  // ← tsup banner가 추가한 것
"use client";  // ← 소스(NavBar.tsx)에 원래 있던 것
import { ... }
```

`"use client"`가 두 번이에요. 이유를 찾아보니 tsup의 `entry` 설정 때문이었어요.

```ts
entry: ["src/**/*.{ts,tsx}", "!src/**/*.stories.{ts,tsx}"]
```

`src/**` glob은 컴포넌트마다 별도 파일을 출력해요. NavBar.tsx → dist/atoms/NavBar/NavBar.mjs 이런 식으로요. 각 출력 파일은 소스의 `"use client"`를 그대로 가지고 있고, 거기에 banner가 한 번 더 붙어서 중복이 생겼어요.

**핵심:** `"use client"`는 파일의 **첫 줄에 있을 때만 directive로 인식**돼요. 파일 중간에 있으면 그냥 문자열 표현식으로 무시돼요.

**해결:** entry를 단일 진입점으로 바꿨어요.

```ts
entry: ["src/index.ts"]
```

이렇게 하면 모든 컴포넌트가 `index.mjs` 하나로 번들링돼요. 소스에 있던 `"use client"`들은 파일 중간에 위치하게 되어 directive로 동작하지 않아요. banner가 파일 첫 줄에 딱 한 번만 붙으니 중복도 사라졌어요.

부수 효과로 `dist/` 폴더도 정리됐어요. 200개 이상의 청크 파일이 5개로 줄었어요.

```
dist/
  index.mjs    ← ESM 번들
  index.js     ← CJS 번들
  index.d.mts  ← ESM 타입 선언
  index.d.ts   ← CJS 타입 선언
  index.css    ← vanilla-extract 컴파일 결과
```

---

### 문제 3 — `React is not defined` 런타임 에러

`transpilePackages`를 제거하고 처음 빌드를 돌렸더니 브라우저에서 이 에러가 났어요.

```
ReferenceError: React is not defined
```

JSX 관련 에러예요. 원인은 **JSX transform 방식**의 불일치였어요.

JSX는 브라우저가 이해하는 코드가 아니에요. 트랜스파일 단계에서 JS로 변환해야 해요. 그 방식이 두 가지예요.

| 방식 | 변환 결과 | React import 필요 여부 |
|---|---|---|
| classic | `React.createElement("div", ...)` | 필요 |
| automatic | `jsx("div", ...)` (react/jsx-runtime) | 불필요 |

Next.js는 SWC로 **automatic** 방식을 써요. 그래서 소스 파일에 `import React from "react"`가 없어도 동작해요.

문제는 tsup이 내부적으로 esbuild를 쓰는데, esbuild의 **기본값이 classic**이라는 거예요. `transpilePackages`가 있을 땐 Next.js SWC가 트랜스파일을 담당했으니 몰랐던 거예요. `dist/` 기반으로 전환하면서 esbuild가 빌드를 맡게 됐고, classic으로 변환된 코드에 `React`가 없으니 런타임 에러가 났어요.

**해결:** tsup에 esbuild 옵션을 추가해서 Next.js와 같은 방식을 쓰도록 맞췄어요.

```ts
esbuildOptions(options) {
  options.jsx = "automatic";
}
```

---

### 문제 4 — CI에서 typecheck 실패

PR을 올리자마자 CI가 터졌어요.

```
error TS2307: Cannot find module 'daenggle-ui' or its corresponding type declarations.
```

CI 워크플로우 순서를 보니 원인이 바로 보였어요.

```yaml
# 이전 순서
- name: Typecheck   # dist/ 없음 → 에러
- name: Build UI    # 이때서야 dist/ 생성
```

로컬에서는 `dist/`가 이미 만들어져 있으니 문제가 없었는데, CI는 항상 클린 환경에서 시작해요. `dist/`가 없는 상태에서 typecheck가 먼저 돌았으니 당연히 실패했죠.

이전엔 `exports`가 `src/`를 가리켜서 TypeScript가 소스에서 직접 타입을 읽었으니 이 문제가 안 보였어요. `dist/` 기반으로 전환하면서 순서의 중요성이 드러난 거예요.

**해결:** `Build UI`를 `Typecheck` 앞으로 옮겼어요.

```yaml
# 수정 후
- name: Build UI    # dist/ 먼저 생성
- name: Typecheck   # dist/index.d.ts 있으니 타입 정상 인식
```

---

### 문제 5 — 클론 직후 IDE 에러

CI는 해결됐는데 다른 문제가 생겼어요. `git clone` 후 `pnpm install`만 하면 IDE에서 `daenggle-ui` import에 빨간 줄이 가득해요. `dist/`가 없기 때문이에요.

매번 `pnpm build:ui`를 수동으로 실행해야 한다면 새로 합류하는 팀원이 혼란스러울 거예요.

**해결:** 루트 `package.json`에 `postinstall` 스크립트를 추가했어요.

```json
"postinstall": "pnpm build:ui"
```

`pnpm install`이 끝나면 자동으로 `pnpm build:ui`가 실행돼서 `dist/`를 만들어요. 이제 클론 후 `pnpm install` 한 번으로 개발 환경이 완전히 갖춰져요.

---

## 변경 결과

### publint 경고

[publint](https://publint.dev)는 npm 패키지의 `package.json` 설정이 올바른지 검사하는 도구예요.

```
# 작업 전
Suggestions:
1. "type" 필드 미명시
2. "sideEffects" 미명시
3. repository.url git+ 형식 아님
4. exports["."].types 타입 ambiguity 경고

# 작업 후
No errors or warnings! ✓
```

### 빌드 산출물

```
# 작업 전 — dist/ 청크 200개 이상
chunk-23MIG7UF.mjs
chunk-24YVP6I5.mjs
chunk-2DCMOM6K.mjs
... (200개 이상)

# 작업 후 — 5개
index.mjs
index.js
index.d.mts
index.d.ts
index.css
```

---

## 마치며

이번 작업에서 가장 인상적이었던 건 **하나의 설정이 모든 문제를 가려줄 수 있다**는 거예요. `transpilePackages` 한 줄이 잘못된 `exports`, 누락된 `.d.ts`, 잘못된 JSX transform을 전부 덮고 있었어요. 로컬에서 잘 돌아가는 게 꼭 올바른 설정을 의미하지는 않아요.

트랜스파일링과 번들링을 공부할 때 개념으로만 알고 있었는데, 이번에 직접 문제를 만나고 고치면서 각 단계가 실제로 어떻게 맞물리는지 이해할 수 있었어요.

> **핵심 교훈**
> - `transpilePackages`와 사전 빌드는 공존하지 않아요. 둘 중 하나만 선택해야 해요.
> - single-file 번들에서 `"use client"` banner는 올바른 패턴이에요. per-file 방식에서 중복이 생기는 거지 banner 자체가 문제가 아니에요.
> - esbuild의 기본 JSX transform은 classic이에요. Next.js(automatic)와 맞추려면 명시적으로 설정해야 해요.
> - CI는 항상 클린 환경이에요. 로컬에서 되는 게 CI에서 안 될 수 있어요.
