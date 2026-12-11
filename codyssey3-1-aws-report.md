# Codyssey B3-1 — 클라우드 환경에서 웹 서비스 인프라 구축

> 구현 및 웹 서비스 실제 검증 성공. **리소스 정리는 사용자 요청으로 보류**이며, 새 실습 자원은 실행 상태로 유지한다. PDF의 원래 서울 리전 조건은 현재 Free Plan 프로젝트의 리전 제한으로 사용자 승인하에 시드니 리전으로 대체했다.

- 수행일: 2026-12-10 (KST)
- 실제 구축·검증 방식: 기존 AWS 콘솔의 CloudShell에서 최소 권한 역할로 AWS CLI 실행, 사용자 PC에서 SSH 및 외부 HTTP 검증
- 리전: Asia Pacific (Sydney), ap-southeast-2
- 프로젝트 태그: `Project=codyssey-3-1`

## 1. 결과 요약

| 검증 | 실제 결과 |
|---|---|
| 계정 플랜 | Free Plan 유지 |
| 미수금 | $0.00 (최종 AWS Settings 청구 화면) |
| 잔여 크레딧 | $99.67 (사전/구축 직후 화면 동일, 청구 집계 지연 가능) |
| VPC 직접 구성 | 성공 |
| IGW 연결 / 라우팅 | 성공 |
| Security Group 최소 인바운드 | 성공 |
| EC2 | t3.micro, running, 상태 검사 Instance=ok / System=ok |
| 저장소 | gp3 8 GiB, 암호화, 종료 시 삭제=true |
| SSH | 성공 (Windows 키 ACL 수정 후) |
| Nginx | active / 문법 검사 성공 |
| 내부 /health | HTTP 200 OK, 응답 OK |
| 외부 /health | HTTP 200 OK, 응답 OK |
| 외부 브라우저 | Codyssey B3-1 페이지 실제 표시 성공 |
| 정리 | 사용자 요청에 따라 실행 유지 (미실시) |

## 2. 아키텍처

![실제 배포 아키텍처](docs/architecture.png)

```text
                       Internet / Client
               +-----------------------------+
               | HTTP 80: everyone           |
               | SSH 22: owner's IPv4 /32    |
               +--------------+--------------+
                              |
                       c31-igw (attached)
                              |
+----------------- Sydney ap-southeast-2 ----------------+
| VPC 10.0.0.0/16 (non-default)                          |
|   c31-rt-public: 10.0.0.0/16 → local                   |
|                  0.0.0.0/0 → c31-igw                  |
|                 | explicit association               |
|  +--------------v-----------------------------------+  |
|  | c31-subnet-public 10.0.1.0/24 (ap-southeast-2a)   |  |
|  | Public IPv4 auto-assignment: on                   |  |
|  |             |                                     |  |
|  | c31-sg-web  TCP 80 open / TCP 22 owner IP only    |  |
|  |             |                                     |  |
|  | c31-ec2-web (t3.micro, AL2023)                    |  |
|  | Private IP 10.0.1.4 / Public IP 3.25.111.159       |  |
|  | Nginx:80, root EBS gp3 8 GiB                     |  |
|  +--------------------------------------------------+  |
+-------------------------------------------------------+

관리 경로: AccountFullAccessRole (최초 역할 준비/관리)
               → c31-lab-execution (시드니 제한 정책)
               → EC2/VPC API
```

HTTP 요청은 공인 IPv4와 연결된 IGW를 통과하고, 보안 그룹의 TCP 80 허용 규칙이 EC2의 Nginx 요청 수신을 허용한다. 응답은 서브넷에 명시적으로 연결한 라우팅 테이블의 기본 경로를 통해 IGW로 나간다. IAM은 패킷이 아닌 AWS 관리 API 권한을 제어한다.

## 3. 구현 자원과 실제 설정

| 리소스 | 이름 | ID / 설정 |
|---|---|---|
| VPC | c31-vpc | vpc-009a59dd098f1d684 / 10.0.0.0/16 / 기본 VPC 아님 |
| Public Subnet | c31-subnet-public | subnet-0bf9110e616e353f6 / 10.0.1.0/24 / ap-southeast-2a / 공인 IP 자동 할당 |
| Internet Gateway | c31-igw | igw-0f293dd6f49b2b7b6 / VPC 연결 완료 |
| Route Table | c31-rt-public | rtb-015957e993c2f300d / local + 0.0.0.0/0 → IGW |
| Route association | public subnet | rtbassoc-08bc521991fefe56b / associated |
| Security Group | c31-sg-web | sg-09bf4c5111ab04d9a |
| EC2 | c31-ec2-web | i-0a069085f720f56f9 / t3.micro / AL2023 |
| EBS | c31-ebs-root | vol-0c5b645c976e061b0 / gp3 8 GiB / 암호화 |
| Key pair | c31-web-key | ED25519, private key ACL 현재 사용자 읽기만 |
| AMI | Amazon Linux 2023 | ami-0c5e8bea0a74ea394 |
| IAM role | c31-lab-execution | 기존 CloudLabLeastPrivilegePolicy 적용, 1시간 STS 세션 |

### 인바운드 보안 그룹

| 프로토콜 | 포트 | 소스 | 근거 |
|---|---:|---|---|
| TCP | 80 | 0.0.0.0/0 | 누구나 웹 페이지에 접속 |
| TCP | 22 | 사용자 현재 공인 IPv4/32 | 사용자 PC에서만 SSH 허용 |

사용자 개인 공인 IP는 증빙 공유 시 마스킹했다. SSH 전체 개방, IPv6 전체 개방, 전체 포트 개방을 하지 않았다. NAT Gateway 0개 및 Elastic IP 0개를 조회로 확인했다.

### 비용 및 보안 안전장치

- 이전 AWS 설정에 있던 기존 챗봇 EC2와 기본 VPC는 변경하지 않았다.
- Free Tier 적격 목록에 t3.micro가 포함되는 것을 확인했다.
- VPC 및 RunInstances의 실제 권한 사전 검증에서 DryRunOperation 응답을 얻었다.
- CPU 크레딧 모드는 standard로 지정하고, IMDSv2를 필수로 설정했다.
- 볼륨 8 GiB, gp3, 암호화, 종료 시 삭제. 추가 EBS, NAT Gateway, Elastic IP, ALB, RDS는 생성하지 않았다. CloudShell의 임시 개인 키 복사본은 삭제했고, 개인 키의 로컬 원본은 Downloads/c31-web-key.pem에서 현재 사용자 읽기만 허용한다. 역할의 임시 STS 자격 증명 변수는 제거했다.
- 기존 IAM 사용자 및 정책을 보존했다. 초기 전체 접근 역할은 최초 실습 역할 준비와 비용 관리 및 조회에 사용했으며, 인프라 생성/조회는 c31-lab-execution으로 실행했다. 실제 호출 주체는 `assumed-role/c31-lab-execution/c31-deploy`이다.
- AWS Settings 청구 화면에서 미수 금액 $0.00, 현재 플랜 무료, 잔여 크레딧 $99.67을 확인했다. 과제의 정확한 사용 크레딧은 정산 지연 때문에 아직 분리해 확정할 수 없다.

### Zero spend 예산 알림

사용자 승인을 받아 AWS Budgets에 `c31-zero-spend`를 생성하고 실제 설정을 재조회했다.

| 항목 | 실제 확인값 |
|---|---|
| 예산 기간 | MONTHLY |
| 금액 | $0.01 USD |
| 알림 조건 | ACTUAL / GREATER_THAN / $0.01 (ABSOLUTE_VALUE) |
| AWS 크레딧 반영 | IncludeCredit=false (크레딧 차감 전 비용 감시) |
| 알림 수신 | EMAIL, 현재 AWS 프로젝트 소유자 이메일 |

알림 구성이 실제 조회에서 확인됐으나 이메일 수신 자체를 확인하지는 않았다. 이는 사용량 경고이며 하드 지출 제한이나 자동 종료 설정은 아니다. Free Plan과 $100 크레딧 범위를 유지하고, 운영 확인이 끝나면 새 실습 리소스만 정리하는 것이 필요하다.

## 4. 실행 검증 및 증빙

- 실제 연결 주소: http://3.25.111.159/
- 기본 제출 방식 A: 브라우저에서 http://3.25.111.159/ 접속. 추가 방식 B: GET http://3.25.111.159/health
- 검증 시간: 2026-12-10 21:35:31 KST (HTTP Date 12:35:31 GMT)
- 외부 브라우저 표시: `Codyssey B3-1 | Nginx is running` 및 `Public web infrastructure lab.`
- 실제 SSH 출력에서 확인한 서버 상태:

```text
status: done
active
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
LISTEN 0 511 0.0.0.0:80 ...
LISTEN 0 511 [::]:80 ...
```

내부 요청과 외부 Windows PC curl 요청 모두 실제로 아래 응답을 반환했다.

```http
HTTP/1.1 200 OK
Server: nginx/1.30.8
Content-Length: 3

OK
```

외부 요청의 실제 Date 헤더: Thu, 10 Dec 2026 12:35:31 GMT.

### 설치 설정

Amazon Linux 2023의 cloud-init에서 `dnf -y install nginx`, 정적 index.html 및 health 파일 생성, `systemctl enable --now nginx`를 실행했다. 초기 설정부터 완료까지 178.15초가 걸렸으며, 종료 로그에서 설치 완료 및 nginx.service 활성화를 확인했다.

![실제 브라우저 성공 화면](docs/http-success.png)

AWS API 조회 증빙: [deployment-evidence.txt](docs/deployment-evidence.txt) (실제 AWS 출력, 사용자 공인 IP 및 AWS 계정 ID 마스킹).

### 추가 재검증 (2026-12-10 21:49 KST)

원래 과제명세의 내부 루트 요청 및 인터넷 아웃바운드 요구를 직접 다시 확인했다.

| 실제 SSH/PC 테스트 | 출력 |
|---|---|
| SSH 로그인, hostname | ip-10-0-1-4.ap-southeast-2.compute.internal |
| systemctl is-active nginx | active |
| EC2 내부 GET localhost/ | 200 |
| EC2 내부 GET localhost/health | HTTP/1.1 200 OK / OK |
| EC2 내부 HTTPS GET example.com/ | 200 |
| PC에서 외부 GET /health | HTTP/1.1 200 OK / OK |

[실제 명령 응답](docs/live-ssh-verification.txt). 또한 [실제 IAM 정책 조회](docs/iam-policy-evidence.txt)에서 연결 정책 1개, 인라인 정책 없음, 액션 및 시드니 조건을 확인했다. Resource=*이므로 리소스 단위 제한은 추가 개선 가능하다.

## 5. 트러블슈팅

| 문제 | 증상 → 가설 → 검증 → 조치 → 결과 |
|---|---|
| 리전 제한 | 서울 리전 선택 불가 → 간편 가입의 홈 리전 제한 → 프로젝트 설정과 공식 문서 대조 → 사용자 승인하에 시드니 사용 → 시드니에 실제 배포 |
| SSH 키 권한 | Windows OpenSSH가 UNPROTECTED PRIVATE KEY FILE / bad permissions로 접속 거부 → 파일 ACL이 과도함 → OpenSSH가 CodexSandboxUsers 권한을 지목 → 상속 제거 및 현재 사용자 읽기만 허용 → SSH 접속 성공 |
| 최초 외부 HTTP 연결 거부 | ERR_CONNECTION_REFUSED → 포트 80 수신 프로세스 준비 전 → SSH에서 cloud-init running, nginx inactive, dnf install 로그 확인 → 설치 완료까지 대기 → nginx active, 80 LISTEN, 내부/외부 HTTP 200 확인 |

재발 방지: 리전과 인증 주체를 생성 전 검증하고, SSH 키의 파일 접근 권한을 제한하며, EC2 running과 웹 서버 준비 완료를 별개의 조건으로 관리한다. 연결 실패를 무조건 보안 그룹 문제로 간주하지 않는다.

## 6. 리소스 정리 체크리스트

사용자가 잠시 실행 상태 유지를 요청했다. 따라서 아래 항목은 정리할 대상이며 아직 삭제하지 않았다. 정리 완료 증빙은 삭제 후 별도로 확보해야 한다.

- [ ] EC2 terminate 및 terminated 상태 확인
- [ ] 루트 EBS 자동 삭제 확인
- [x] Elastic IP 미할당 확인
- [x] 과제 VPC NAT Gateway 미생성 확인
- [ ] 새 Key Pair 삭제
- [ ] 보안 그룹 삭제
- [ ] 명시적 라우팅 연결 해제 및 라우팅 테이블 삭제
- [ ] IGW 분리 및 삭제
- [ ] Public Subnet 삭제
- [ ] VPC 삭제
- [ ] 새 실습 IAM 역할 정책 분리 및 삭제
- [x] 기존 기본 VPC와 기존 챗봇 인스턴스 보존 (구축 과정)
- [x] Free Plan 유지 및 청구 화면 확인 ($0.00 미수금)

## 7. 명세 및 가이드 대응

| 가이드 필수 항목 | 판정 |
|---|---|
| 서울 리전 | 사용자 승인 대체: 시드니. PDF 원문 그대로는 충족하지 않음 |
| IAM 최소 권한 역할 | 완료 |
| 별도 VPC, public subnet, IGW, route table | 완료 |
| HTTP 80 전체, SSH 22 내 IP | 완료 |
| micro EC2 1대, gp3 8–10 GiB | 완료 |
| 설치 및 실제 SSH, Nginx, 외부 접속 | 완료 |
| 아키텍처 다이어그램 | 본 문서 및 실제 구성 다이어그램 PNG 제공 |
| 실제 실행 증빙 | AWS API 원본 로그 및 실제 HTTP 출력 포함; 브라우저 성공 스크린샷 제공 |
| 트러블슈팅 1건 이상 | 3건 기록 |
| 비용 안전장치 | Free Plan 및 크레딧 조회 완료. Zero spend 예산 알림 설정 및 조회 검증 완료 |
| 리소스 정리 | 사용자 요청으로 보류; 향후 정리 필요 |
| 보너스 HTTPS, Docker | 범위 외 (불필요한 서비스 금지) |

공식 참고:
- [AWS 프로젝트 리전 제한](https://docs.aws.amazon.com/accounts/latest/reference/project-regions.html)
- [AWS 무료 플랜 및 비용](https://docs.aws.amazon.com/accounts/latest/reference/view-billing-information.html)
- [AWS 신규 가입 방식에서의 Billing](https://docs.aws.amazon.com/cost-management/latest/userguide/bcm-lite-cost-management.html)
- [AWS EC2 Free Tier](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html)



## 8. 평가 준비 및 제출 점검

- [시연 순서와 실습 명령](docs/evaluation-demo.md)
- [평가 질문 대비](docs/evaluation-qa.md)
- [명세 및 PDF 충족 감사](docs/requirements-audit.md)
- [미완료 정리 체크리스트](docs/cleanup-checklist.md)


### 21:57 KST 평가용 추가 검증

[평가용 미니 실습](docs/evaluation-practice.md) 6가지 실행 및 [실제 AWS 조회·IAM 정책 모의평가 출력](docs/evaluation-practice-evidence.txt)을 추가하였다. 허용 EC2 액션은 allowed, S3/RDS/IAM 사용자 생성은 implicitDeny를 확인했다. 실제 인프라 변경은 하지 않았고 서버를 실행 상태로 유지했다.
