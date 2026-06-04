# Terraform으로 프론트엔드 서버 인프라 구축하기

## 글쓴이 환경

| 항목         | 버전                  |
| ------------ | --------------------- |
| Terraform    | 1.12                  |
| AWS Provider | 5.100                 |
| OS           | macOS Sequoia 15.5    |
| 대상 리전    | ap-northeast-2 (서울) |

---

## 들어가며

처음엔 저도 "프론트엔드 앱 하나 올리는 데 Terraform이 필요해?" 싶었어요.

그런데 수동으로 AWS 콘솔 클릭해서 만든 인프라는 어떻게 만들었는지 기억이 안 남아요. 6개월 뒤에 같은 환경을 다시 만들어야 할 때 처음부터 다시 클릭하거나, 이미 있는 설정을 건드렸다가 뭘 바꿨는지 추적이 안 되거나. 그게 인프라 드리프트고, 직접 겪고 나서야 IaC가 왜 필요한지 와닿았어요.
특히 이 프로젝트도 25년 11월에 마무리했다가, 다시 26년 5월에 새로 시작하면서 머리속에서 사라져버렸죠.

이 글은 Next.js 앱을 AWS EC2 + k3s 위에 올리면서 Terraform으로 인프라 전 계층을 코드화한 경험이에요. 겪었던 문제들 위주로 적었으니 비슷한 상황에 놓인 분들한테 도움이 됐으면 해요.

---

## 왜 프론트 서버도 인프라를 직접 관리하나

"프론트는 Vercel 쓰면 되는 거 아니야?" 라고 할 수 있는데, 그건 사실이에요. Vercel이나 Netlify 쓰면 이런 거 안 해도 돼요.

> 사실 Vercel이나 Netlify가 관리하는 프론트 인프라도 궁금하지 않나요? 🤔 저는 그렇게 서버리스부터 인프라에 관심을 가지게 되었답니다 =)

근데 이 프로젝트에서 직접 관리하기로 한 데는 이유가 있어요.

### 프론트 서버도 죽으면 끝이에요

백엔드 서버가 죽으면 데이터를 못 가져오니까 기능이 망가지지만, 페이지 자체는 떠요. 에러 상태나 빈 화면이 보이는 정도예요.
프론트 서버가 죽으면 사이트가 통째로 없어져요. 사용자 입장에서 502 Bad Gateway거나 연결 거부예요. 그래서 프론트 서버를 관리하는 것도 중요한 일이에요.

무엇보다 SSR 구조에서 Next.js는 정적 파일 서버가 아니라 요청마다 페이지를 서버에서 렌더링하는 HTTP 서버예요. CloudFront가 정적 에셋은 캐싱해도, SSR 페이지나 API 라우트는 전부 EC2까지 직접 들어와요. 결국 백엔드랑 동등하게 트래픽을 처리하는 서버인 거예요.

그러니까 자동 재시작, 무중단 배포, 헬스체크가 백엔드만큼 중요해요.

### 인프라를 코드로 관리하면 생기는 것들

**환경 재현성**: `terraform apply` 한 번으로 동일한 환경을 다시 만들 수 있어요. EC2 날아가도, 리전 옮겨도, 새 프로젝트를 시작해도 코드 그대로 실행하면 돼요.

**드리프트 방지**: 콘솔에서 누군가 SG 규칙 하나 바꾸면 코드랑 실제 인프라가 달라져요. `terraform plan`은 그 차이를 바로 보여줘요.

**변경 이력**: 인프라 변경이 전부 Git 커밋으로 남아요. 누가 언제 뭘 바꿨는지 추적할 수 있어요.

**자동 TLS**: cert-manager가 Let's Encrypt 인증서 발급과 갱신을 자동으로 해요. 인증서 만료로 사이트 죽는 일이 없어요.

**운영 가시성**: Prometheus + Grafana로 SSR 응답 코드, 파드 재시작 횟수, 메모리 사용량을 실시간으로 볼 수 있어요.

### DevOps 학습 목적

솔직히 말하면 이 부분도 커요.

Vercel 쓰면 인프라가 어떻게 돌아가는지 볼 수가 없어요. 직접 VPC 만들고, 서브넷 나누고, SG 규칙 설정하고, CloudFront 연결하고, ACM 인증서 발급받는 과정을 하나하나 겪으면서 AWS 서비스들이 어떻게 연결되는지 이해했어요. 트러블슈팅 과정에서 Terraform state가 어떻게 동작하는지, DNS 전파가 어떻게 이루어지는지도 직접 경험했고요.

"이건 어떻게 동작하지?" 싶은 게 있을 때 콘솔 버튼 클릭이 아니라 코드로 직접 만져보는 게 훨씬 많이 남았어요.

---

## 구성한 인프라

```
User
  └─ HTTPS ──▶ CloudFront (CDN + ACM TLS)
                  └─▶ Route53 (A record)
                        └─▶ Elastic IP
                              └─▶ EC2 t3.small (ap-northeast-2)
                                    └─▶ k3s
                                          └─▶ Traefik Ingress
                                                └─▶ Next.js Pod

Terraform ──▶ S3 Remote Backend (tfstate + state lock)
```

Terraform으로 코드화한 리소스:

| 파일            | 리소스                                      |
| --------------- | ------------------------------------------- |
| `vpc.tf`        | VPC, Public Subnet, IGW, Route Table        |
| `security.tf`   | Security Group + 독립 ingress/egress rule   |
| `ec2.tf`        | EC2 t3.small, Key Pair                      |
| `acm.tf`        | ACM 인증서 (us-east-1), Route53 DNS 검증    |
| `cloudfront.tf` | CloudFront Distribution, HTTPS 리다이렉트   |
| `route53.tf`    | 호스팅 존, A record, ACM 검증 CNAME         |
| `backend.tf`    | S3 Remote Backend, us-east-1 provider alias |

---

## 겪었던 문제들

### 1. apply 중 네트워크 단절 — state serial 충돌

**무슨 일이 있었냐면**

`terraform apply` 가 한참 돌아가다가 네트워크가 끊겼어요. 로컬에 `errored.tfstate` 가 생겼고, 일부 리소스는 이미 AWS에 만들어진 상태였어요. 다시 실행하니까 이런 오류가 떴어요.

```
Error: state serial out of order
```

로컬 state serial이 6인데 S3는 이미 7로 커밋돼 있었던 거예요.

**왜 그랬냐면**

Terraform은 apply가 완전히 끝나기 전에 중간 성공 상태를 S3에 먼저 커밋했어요. 그러다 끊기면 로컬엔 실패 직전 snapshot이 남고, S3엔 부분 성공 상태가 남아서 serial이 어긋났던 거예요.

**어떻게 해결했냐면**

`errored.tfstate`는 신뢰하면 안 돼요. 삭제하고 S3 state를 기준으로 삼았어요. 그런데 이미 AWS에 생성된 리소스(CloudFront, EC2, EIP, Route53 A record)가 state에는 없었어서, 콘솔에서 하나씩 확인하고 `terraform import`로 등록했어요.

```bash
terraform import aws_cloudfront_distribution.main E1SOW8DCGOWN9W
terraform import aws_instance.k3s i-0ff52e0ea50e7a84f
terraform import aws_eip.k3s eipalloc-0a39db95e5bc75c15
```

이후로는 apply 중에 네트워크 끊기는 상황을 대비해서 중요한 리소스는 apply 후 `terraform state list`로 등록 여부를 꼭 확인하게 됐어요.

---

### 2. Security Group 규칙 수 초과

**무슨 일이 있었냐면**

CloudFront에서만 오는 트래픽만 받으려고 SG 인바운드를 CloudFront origin IP로 제한하려 했어요. AWS IP 범위 JSON에서 CloudFront origin IP를 파싱하니까 44개가 나왔고, HTTP + HTTPS 두 포트니까 88개 규칙이 필요했어요. 그런데 AWS SG 기본 한도가 60이라 바로 막혔어요.

```
Error: RulesPerSecurityGroupLimitExceeded
```

그래서 AWS Managed Prefix List(`com.amazonaws.global.cloudfront.origin-facing`)로 바꿨는데 똑같이 터졌어요.

**왜 그랬냐면**

Managed Prefix List를 SG 규칙 1개로 계산할 거라 생각했는데, AWS는 prefix list 내 항목 수를 기준으로 할당량을 차감했던 거예요. 그 prefix list 안에 항목이 88개 들어있어서 결과가 똑같았던 거예요.

**어떻게 해결했냐면**

SG는 `0.0.0.0/0`으로 열고, CloudFront에 Custom Header(`X-Origin-Verify`)를 설정해서 EC2 Traefik에서 헤더 검증으로 직접 접근을 차단하는 방식으로 전환했어요. 인프라 레벨 제한 대신 애플리케이션 레벨에서 origin을 검증하는 거예요.

---

### 3. ACM 인증서 DNS 검증 무한 대기

**무슨 일이 있었냐면**

`aws_acm_certificate` 리소스를 만들고 Route53에 CNAME 검증 레코드도 정상으로 등록됐는데, 인증서 상태가 `PENDING_VALIDATION`에서 1시간 넘게 안 바뀌었어요.

**왜 그랬냐면**

도메인 네임서버가 Gabia 기본 NS로 되어 있었어요. Route53 호스팅 존에 CNAME을 아무리 잘 만들어도, 실제 DNS 쿼리는 Gabia NS로 라우팅되니까 ACM이 그 레코드를 찾을 수가 없었어요.

```
도메인 등록 (Gabia)
  └─ NS: Gabia 기본 NS  ← 여기가 문제

Route53 호스팅 존
  └─ CNAME 검증 레코드: 있음
  └─ NS: ns-xxx.awsdns-xx.net  ← 여기를 봐야 하는데 못 봄
```

**어떻게 해결했냐면**

Gabia 관리 패널에서 네임서버를 Route53 호스팅 존 NS 4개로 교체했어요. NS 전파 확인 후 약 15분 만에 검증이 완료됐어요. 앞으로 Route53에서 도메인을 관리할 때는 등록 도메인의 NS가 Route53을 가리키는지 먼저 확인해야 한다는 걸 배웠어요.

---

### 4. SG description 변경이 강제 replace를 유발한 문제

**무슨 일이 있었냐면**

Security Group의 `description` 필드를 수정했더니 Terraform plan에 `destroy and then create replacement`가 찍혔어요. AWS에서 SG description은 생성 후 변경이 불가능해서 Terraform이 교체로 처리했던 거예요.

근데 교체 순서가 문제였어요. Terraform이 old SG를 먼저 destroy하려는데, EC2가 아직 거기 붙어있으니까 AWS가 삭제를 거부하고 15분 넘게 멈춰있었어요.

`create_before_destroy = true`를 lifecycle에 추가했더니 이번엔 같은 이름으로 SG를 새로 만들려다가 `InvalidGroup.Duplicate`가 떴어요. 기존 SG가 아직 살아있는데 같은 이름으로 만들 수는 없으니까요.

**어떻게 해결했냐면**

description을 현재 AWS에 있는 값 그대로 맞춰서 SG 교체 자체를 없앴어요. AWS에서 SG description은 불변이라는 걸 처음에 알았으면 시간을 많이 아꼈을 텐데, 직접 막혀봐야 기억에 남더라고요.

---

### 5. 독립 SG rule 리소스와 인라인 rule 중복

**무슨 일이 있었냐면**

기존에 `aws_security_group` 내부에 인라인으로 정의했던 규칙을 `aws_vpc_security_group_ingress_rule` 독립 리소스로 분리했어요. 적용하니까 HTTP, HTTPS는 성공했는데 SSH와 egress가 실패했어요.

```
InvalidPermission.Duplicate: the specified rule already exists
```

**왜 그랬냐면**

SSH 22 규칙과 egress all 규칙은 이미 인라인으로 AWS에 존재하고 있었어요. Terraform은 state에 없으니까 새로 만들려 했고, AWS는 이미 있으니까 거부했던 거예요.

**어떻게 해결했냐면**

기존 규칙 ID를 AWS CLI로 조회해서 import했어요.

```bash
aws ec2 describe-security-group-rules \
  --filters "Name=group-id,Values=sg-0a77fba5ea1aa3a80" \
  --query 'SecurityGroupRules[*].{RuleId:SecurityGroupRuleId,FromPort:FromPort,IsEgress:IsEgress}'

terraform import aws_vpc_security_group_ingress_rule.ssh sgr-014d8abe79bddd3cf
terraform import aws_vpc_security_group_egress_rule.all sgr-0a8b8a09be6a96b78
```

이후 apply에서 `No changes`가 나왔어요.

---

## 마무리

Terraform 처음 써보면서 "코드로 인프라 관리한다"는 게 어떤 의미인지 몸으로 느꼈어요. 콘솔 클릭은 실패해도 흔적이 없는데, Terraform은 실패해도 어디서 왜 실패했는지 로그가 남고 재시도가 가능해요.

특히 state 관리는 생각보다 훨씬 중요했어요. state가 실제 인프라랑 맞지 않으면 apply가 엉뚱한 걸 만들거나 지우려고 해서, 항상 state 상태를 신뢰할 수 있도록 유지하는 게 핵심이라는 걸 배웠어요.

비슷한 삽질을 하고 계신 분이 있다면 편하게 댓글이나 이슈로 남겨 주세요. 저도 아직 모르는 게 많아서, 다른 분들이 어떻게 풀었는지 궁금하기도 해요.

읽어 주셔서 감사합니다.
