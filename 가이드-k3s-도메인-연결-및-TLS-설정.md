# k3s 도메인 연결 및 TLS 설정

> **관련 PR:** [#31](https://github.com/kweonsikyung/DaenggleJeju/pull/31) | **작업일:** 2026-05-26

---

## 들어가며

IP 주소(`43.202.44.108`)로 접속하던 서버에 `daengglejeju.cloud` 도메인을 연결하고, HTTPS를 붙이는 과정을 기록해요.

단순히 "이 명령어를 실행하세요"로 끝내지 않고, 각 단계에서 어떤 일이 일어나는지 이해하면서 설정할 수 있도록 써요.

---

## 전체 흐름

```
브라우저 → daengglejeju.cloud
              ↓ (DNS 조회)
          43.202.44.108  ← 가비아 A 레코드
              ↓
       Traefik Ingress   ← k3s 기본 내장
              ↓
    cert-manager TLS 인증서 자동 발급
              ↓
     daengglejeju-web Pod
```

---

## 개념 이해

### LoadBalancer vs Ingress — 뭐가 다른가요?

처음에 Service를 `type: LoadBalancer`로 설정했어요. k3s에는 klipper-lb라는 내장 로드밸런서가 있어서 노드 포트를 직접 열어줘요.

```
브라우저 :80 → 노드 IP:80 → Service → Pod
```

단순하지만 도메인 기반 라우팅과 TLS를 붙이기 어려워요. 서비스가 여러 개 생기면 포트 충돌도 생기고요.

Ingress는 HTTP 레이어에서 동작해요. 하나의 진입점(80/443)에서 `Host` 헤더를 보고 어느 서비스로 보낼지 결정해요.

```
브라우저 :443 → Traefik Ingress
                   ├─ daengglejeju.cloud → daengglejeju-web:80
                   └─ other.com          → other-service:80
```

그래서 Service를 `ClusterIP`로 바꿨어요. 외부에서 직접 접근하는 게 아니라 Ingress가 내부에서 연결해주니까요.

### cert-manager — TLS 인증서를 어떻게 자동으로 발급하나요?

HTTPS를 쓰려면 TLS 인증서가 필요해요. Let's Encrypt는 무료 인증서를 발급해주는 CA(인증기관)예요.

수동으로 발급받으면 90일마다 갱신해야 해요. cert-manager는 이 과정을 k8s 안에서 자동화해요.

동작 방식은 HTTP-01 챌린지예요.

```
1. cert-manager가 Let's Encrypt에 "daengglejeju.cloud 인증서 주세요" 요청
2. Let's Encrypt: "http://daengglejeju.cloud/.well-known/acme-challenge/<token> 에 이 값 올려봐"
3. cert-manager가 Ingress에 임시 경로 자동 생성
4. Let's Encrypt가 그 경로를 실제로 접속해서 도메인 소유 확인
5. 확인 완료 → 인증서 발급
6. cert-manager가 k8s Secret에 저장, 90일마다 자동 갱신
```

DNS가 먼저 전파돼 있어야 4번 단계가 성공해요.

---

## 설정 파일 설명

### ClusterIssuer — cert-manager에게 "어느 CA에서 발급받을지" 알려줘요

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

`ClusterIssuer`는 네임스페이스에 묶이지 않아요. `Issuer`는 같은 네임스페이스 안의 리소스에만 인증서를 발급하는데, `ClusterIssuer`는 클러스터 전체에서 써요.

`solvers.http01.ingress.class: traefik`은 챌린지 응답용 임시 Ingress를 Traefik 클래스로 만들라는 의미예요.

### Ingress — 도메인별 라우팅과 TLS를 설정해요

```yaml
# infra/k8s/ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: daengglejeju-web
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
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
      ...
```

`annotations`의 `cert-manager.io/cluster-issuer: letsencrypt-prod`가 핵심이에요. cert-manager가 이 어노테이션을 감지해서 `letsencrypt-prod` ClusterIssuer로 TLS 인증서를 자동 발급하고, `secretName: daengglejeju-tls`에 저장해요.

---

## 최초 1회 설정

### DNS A 레코드 등록 (가비아)

| 호스트 | 타입 | 값 |
|--------|------|-----|
| `@` | A | `43.202.44.108` |
| `www` | A | `43.202.44.108` |

전파 확인:

```bash
dig daengglejeju.cloud +short
# 43.202.44.108 이 출력되면 전파 완료
```

### cert-manager 설치 (서버에서 1회)

```bash
ssh -i <키파일> ubuntu@43.202.44.108
sudo kubectl apply -f https://github.com/cert-manager/cert-manager/releases/latest/download/cert-manager.yaml
```

설치 확인:

```bash
sudo kubectl get pods -n cert-manager
# NAME                                      READY   STATUS
# cert-manager-xxxx                         1/1     Running
# cert-manager-cainjector-xxxx              1/1     Running
# cert-manager-webhook-xxxx                 1/1     Running
```

세 Pod 모두 `Running`이어야 해요. `cainjector`와 `webhook`이 올라오기까지 1~2분 걸릴 수 있어요.

---

## 배포 후 확인

PR 머지 → GitHub Actions 완료 후 서버에서 확인해요.

```bash
# TLS 인증서 발급 상태
sudo kubectl get certificate
# NAME               READY   SECRET              AGE
# daengglejeju-tls   True    daengglejeju-tls    2m

# Ingress 상태
sudo kubectl get ingress
```

`READY: True`면 인증서 발급 완료예요. 브라우저에서 `https://daengglejeju.cloud` 접속해서 자물쇠 아이콘을 확인해요.

인증서 발급이 안 됐다면:

```bash
sudo kubectl describe certificate daengglejeju-tls
sudo kubectl describe certificaterequest
# Events 섹션에 실패 이유가 나와요
```

---

## 마치며

이 설정에서 가장 중요한 포인트 두 가지예요.

첫째, **DNS가 먼저 전파돼 있어야 해요.** cert-manager의 HTTP-01 챌린지는 Let's Encrypt가 실제로 도메인에 접속해서 검증해요. DNS 전파 전에 배포하면 챌린지가 실패해요.

둘째, **Service 타입을 `LoadBalancer`에서 `ClusterIP`로 바꾼 이유**는 Ingress가 외부 트래픽을 대신 처리하기 때문이에요. `LoadBalancer`를 그대로 두면 두 경로가 동시에 열려서 충돌이 생길 수 있어요.
