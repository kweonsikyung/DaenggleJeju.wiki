# k3s 도메인 연결 및 TLS 설정

> **관련 PR:** [#31](https://github.com/kweonsikyung/DaenggleJeju/pull/31) | **작업일:** 2026-05-26

---

## 목차

- [들어가며](#들어가며)
- [0단계 — 왜 LoadBalancer 대신 Ingress인가요?](#0단계--왜-loadbalancer-대신-ingress인가요)
- [1단계 — DNS A 레코드 등록](#1단계--dns-a-레코드-등록)
- [2단계 — cert-manager 설치](#2단계--cert-manager-설치)
- [3단계 — ClusterIssuer 생성](#3단계--clusterissuer-생성)
- [4단계 — Ingress 생성](#4단계--ingress-생성)
- [5단계 — Service 타입 변경](#5단계--service-타입-변경)
- [6단계 — 배포 및 확인](#6단계--배포-및-확인)
- [마치며](#마치며)

---

## 들어가며

이 가이드는 k3s 위에서 돌고 있는 Next.js 앱에 커스텀 도메인(daengglejeju.cloud)과 HTTPS를 붙이는 전체 과정을 다뤄요. 배포 초기엔 IP 직접 접속으로만 확인하고 있었는데, 실제 서비스처럼 도메인과 TLS를 붙이는 작업을 진행했어요.

작업이 끝나면 이런 흐름이 만들어져요.

```
브라우저 → daengglejeju.cloud
              ↓  (DNS: 가비아 A 레코드)
        43.202.44.108
              ↓  (Traefik Ingress)
    cert-manager가 TLS 인증서 자동 발급
              ↓
     daengglejeju-web Pod
```

---

## 0단계 — 왜 LoadBalancer 대신 Ingress인가요?

처음엔 `Service type: LoadBalancer`로 설정했어요. k3s에는 klipper-lb가 내장돼 있어서 노드 포트를 직접 열어주기 때문에 단순하게 외부 접근을 뚫을 수 있어요. 다만 서비스가 늘어나는 상황을 생각하면 한계가 있었어요.

- 도메인 기반 라우팅을 할 수 없어요 (포트로만 구분)
- TLS를 Kubernetes 레이어에서 처리할 수 없어요
- 서비스가 늘어나면 포트 충돌이 생겨요

Ingress는 HTTP 레이어에서 동작해서 하나의 진입점(80/443)에서 Host 헤더를 보고 어느 서비스로 보낼지 결정해요. k3s는 Traefik을 기본으로 내장하고 있어서 별도 설치 없이 바로 Ingress Controller로 쓸 수 있어요.
> Traefik은 Kubernetes에서 외부 트래픽을 내부 서비스로 연결해주는 리버스 프록시예요.

Ingress를 쓰면 Service는 더 이상 외부로 열릴 필요가 없어요. 그래서 `type: LoadBalancer` → `type: ClusterIP`로 바꿨어요. ClusterIP는 클러스터 내부에서만 접근 가능한 기본값이에요.

---

## 1단계 — DNS A 레코드 등록

브라우저가 daengglejeju.cloud를 입력하면 DNS 서버에 "이 도메인의 IP가 뭐야?"라고 물어보기 때문에, 가비아 DNS에 A 레코드를 등록해서 서버 IP를 알려줘야 해요.

**가비아 DNS 관리 → DNS 레코드 수정**에서 아래 두 개를 추가해요.

| 호스트 | 타입 | 값 | TTL |
|--------|------|-----|-----|
| `@` | A | `43.202.44.108` | 600 |
| `www` | A | `43.202.44.108` | 600 |

`@`는 루트 도메인(`daengglejeju.cloud`)을, `www`는 `www.daengglejeju.cloud`를 뜻해요.
TTL은 DNS 캐시 유효 시간(초)으로, 600초면 변경 후 최대 10분이면 전파돼요.

전파됐는지 확인:

```bash
dig daengglejeju.cloud +short
# 43.202.44.108 이 나오면 전파 완료
```

cert-manager의 TLS 인증서 발급은 DNS 전파 이후에 해야 해요. Let's Encrypt가 실제로 도메인에 접속해서 소유권을 확인하기 때문이에요.

---

## 2단계 — cert-manager 설치

TLS 인증서를 수동으로 발급하면 90일마다 갱신해야 하는데, cert-manager는 이 과정을 자동화해주는 Kubernetes 컨트롤러예요. Let's Encrypt에 인증서를 요청하고, 만료 전에 알아서 갱신해요.

서버에 SSH로 접속해서 설치해요.

```bash
ssh -i <키파일> ubuntu@43.202.44.108
sudo kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml
```

설치가 완료되면 `cert-manager` 네임스페이스에 세 개의 Pod이 올라와요.

```bash
sudo kubectl get pods -n cert-manager
NAME                                       READY   STATUS    AGE
cert-manager-xxxxxxxxx                     1/1     Running   1m
cert-manager-cainjector-xxxxxxxxx          1/1     Running   1m
cert-manager-webhook-xxxxxxxxx             1/1     Running   1m
```

세 Pod 모두 Running이어야 하고, cainjector와 webhook이 올라오는 데 1~2분 걸릴 수 있어요.

---

## 3단계 — ClusterIssuer 생성

cert-manager에게 "인증서를 어디서 받아와?"를 알려주는 리소스예요.

```yaml
# infra/k8s/cert-issuer.yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: kweonsikyung@gmail.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
      - http01:
          ingress:
            class: traefik
```

`ClusterIssuer`는 네임스페이스에 묶이지 않아서 클러스터 어디서든 이 Issuer를 참조할 수 있어요. 단일 네임스페이스에만 적용되는 Issuer와 다른 점이에요.

`solvers.http01`은 Let's Encrypt가 도메인 소유를 확인하는 방식으로,
cert-manager가 Traefik Ingress에 임시 경로(/.well-known/acme-challenge/<token>)를 자동으로 만들고, Let's Encrypt가 그 경로로 접속해서 검증해요.

---

## 4단계 — Ingress 생성

이제 Traefik에게 "이 도메인은 이 서비스로 보내줘, 그리고 TLS도 붙여줘"를 알려줘요.

```yaml
# infra/k8s/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: daengglejeju-web
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    traefik.ingress.kubernetes.io/router.entrypoints: web,websecure
    traefik.ingress.kubernetes.io/router.middlewares: default-redirect-https@kubernetescrd
spec:
  ingressClassName: traefik
  tls:
    - hosts:
        - daengglejeju.cloud
        - www.daengglejeju.cloud
      secretName: daengglejeju-tls
  rules:
    - host: daengglejeju.cloud
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: daengglejeju-web
                port:
                  number: 80
    - host: www.daengglejeju.cloud
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: daengglejeju-web
                port:
                  number: 80
```

핵심 부분만 짚어볼게요.

- `annotations.cert-manager.io/cluster-issuer: letsencrypt-prod` — cert-manager가 이 어노테이션을 보고 자동으로 TLS 인증서 발급을 시작해요.
- `tls.secretName: daengglejeju-tls` — 발급받은 인증서가 저장될 Secret 이름으로, cert-manager가 직접 만들어요.
- `router.middlewares: default-redirect-https` — HTTP로 들어온 요청을 HTTPS로 리다이렉트해요.

---

## 5단계 — Service 타입 변경

Ingress가 외부 트래픽을 받으니까 Service는 클러스터 내부에서만 접근 가능하면 돼요.

```yaml
# infra/k8s/service.yaml
spec:
  type: ClusterIP  # LoadBalancer에서 변경
```

---

## 6단계 — 배포 및 확인

PR을 머지하면 GitHub Actions가 `infra/k8s/` 아래 파일들을 서버에 배포해요.

배포 완료 후 서버에서 확인해요.

```bash
# TLS 인증서 발급 상태
sudo kubectl get certificate

NAME               READY   SECRET              AGE
daengglejeju-tls   True    daengglejeju-tls    2m
```

`READY: True`면 인증서 발급이 완료된 거예요. 브라우저에서 https://daengglejeju.cloud/ 접속해서 자물쇠 아이콘을 확인해요.

인증서 발급이 안 됐을 때는 이 명령어로 원인을 확인할 수 있어요.

```bash
sudo kubectl describe certificate daengglejeju-tls
# Events 섹션에 실패 이유가 나와요
```

---

## 마치며

이번 작업을 통해 k3s 환경에서 LoadBalancer와 Ingress가 어떻게 다르게 동작하는지, Traefik이 실제로 어떤 역할을 하는지 직접 손으로 확인할 수 있었어요. 이론으로만 알던 것들이 설정 파일 하나하나를 연결하면서 실제로 어떻게 맞물리는지 이해됐어요.

특히, LoadBalancer는 결국 포트 단위로만 트래픽을 열어주는 구조라는 걸 직접 겪으면서 이해했어요. 서비스가 늘어나면 포트 충돌이 날 수밖에 없는 이유가 와닿았고, Ingress로 넘어가면서 Traefik이 Host 헤더를 보고 라우팅한다는 게 실제로 어떻게 동작하는지도 확인할 수 있었어요.

이제 daengglejeju.cloud로 접속하면 자물쇠 아이콘과 함께 HTTPS가 붙어요. 
인프라 설정이 익숙하지 않아서 막히는 부분도 있었는데, 각 단계가 왜 필요한지 이해하면서 진행하니 전체 흐름이 자연스럽게 연결됐어요. 

궁금한 점이나, 피드백은 언제든지 환영합니다 =)
