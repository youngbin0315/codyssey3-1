# Codyssey B3-1 | 평가 당일 실습 시연 가이드

> 목표: 화면을 보여주는 데서 끝내지 않고 각 설정이 왜 필요한지, 실제 연결과 오류 해결의 근거가 무엇인지 설명한다. 기존 서버를 그대로 시연하는 문서이며, 새로운 리소스를 만들거나 장애를 일부러 발생시키지 않는다.

- 현재 환경: Sydney (ap-southeast-2) — Free Plan 간편 가입 계정의 지정 리전. 원래 명세의 서울 리전은 대체 진행 승인 사항이며 평가자에게도 설명한다.
- 현재 배포: `c31-ec2-web`, `t3.micro`, Amazon Linux 2023
- 실습 URL: http://3.25.111.159/
- 추가 검증: http://3.25.111.159/health
- 가이드 기준: 평가 직후 정리 시연. 아직 AWS 리소스는 삭제하지 않았다.
- 최종 실제 재검증: 2026-12-10 21:49:09~21:49:10 KST. 결과는 [live-ssh-verification.txt](live-ssh-verification.txt).

## 0. 평가 직전 5분 점검

1. AWS 콘솔이 사용 중인 프로젝트에 로그인되어 있고 시드니 리전인지 확인한다.
2. EC2 → Instances → `c31-ec2-web` 검색 → Running 및 상태 검사 통과, 현재 Public IPv4 확인.
3. Public IP가 이전과 동일한지 확인한다. 중지/시작 또는 재생성 후 바뀌었으면 아래 명령과 README를 새 IP로 갱신한다.
4. Windows PowerShell에서 SSH 접속과 외부 HTTP를 테스트한다. 새 장소라면 현재 공인 IP가 기존 SSH /32 규칙과 일치하는지 먼저 확인한다. 바뀌었다면 지정된 개인 IP만 허용하도록 관리 담당자가 수정한 후 다시 시도한다.
5. `README.md`, 아키텍처 PNG, 트러블슈팅, 정리 체크리스트를 미리 열어 둔다. 키 내용, 액세스 키, 이메일, 계정 ID는 화면 공유 및 캡처에서 가린다.
6. 과제 명세와 다른 두 사항: 서울 대신 시드니, 실습 정리 보류. **평가 시작 전에 설명**하고, 평가가 끝나면 종료·삭제 뒤 체크리스트에 실제 증빙을 추가한다.

## 1. 시연 흐름 (약 8~12분)

| 시간 | 보여줄 화면 | 평가자에게 설명할 핵심 |
|---|---|---|
| ~1분 | 아키텍처 PNG | 외부 요청 → IGW → VPC/서브넷 → SG → EC2/Nginx, 응답 경로 및 IAM 분리 |
| 1~3분 | VPC 콘솔: VPC, Subnet, IGW, Route Table | CIDR, AZ, IGW attach, 라우팅 테이블 실제 연결 및 기본 경로 |
| 3~4분 | EC2 Security Groups | TCP 80 전체, TCP 22 사용자 IPv4/32, 다른 인바운드 미허용 |
| 4~5분 | IAM Roles 및 정책 | 역할에 연결된 사용자 지정 제한 정책, 액션/리전 제한 |
| 5~7분 | EC2 상세, SSH, Nginx 및 내부/외부 요청 | t3.micro, 퍼블릭 IP, 8 GiB gp3, active, 80 LISTEN, 각각 200 |
| 7~8분 | 브라우저, /health 및 증빙 | 방식 A를 기본으로 B를 추가 검증한 이유 |
| 8~10분 | 트러블슈팅, Billing/Budgets | 가설 기반 실제 장애 조치 2건, 비용 알림 및 정리 추적 |
| 평가 마지막 | 정리 체크리스트 | 사용할 대상의 ID 확인 후 종료/삭제 증빙 및 다음 날 비용 조회 |

## 2. 아키텍처 1분 설명

![실제 배포 구조](architecture.png)

> VPC는 클라우드 안에서 격리된 제 네트워크입니다. 10.0.0.0/16을 할당한 VPC 안에 10.0.1.0/24 크기의 서브넷 하나를 만들고 한 가용 영역에 배치했습니다. IGW를 VPC에 붙인 뒤 이 서브넷에 명시적으로 연결된 별도 라우팅 테이블에서 외부 목적지인 0.0.0.0/0의 다음 홉을 IGW로 설정했습니다. 웹 서버에는 공인 IPv4가 있으므로 인터넷과 왕복 통신할 수 있고, SG는 HTTP 80만 모두에게, SSH 22는 제 공인 IP 하나에만 허용합니다. 요청이 Nginx의 80번 포트까지 도달하고 응답이 IGW로 돌아갑니다. IAM은 인터넷 요청을 필터링하는 장치가 아니라 이 인프라를 관리하는 AWS API 호출 권한입니다.

라우팅 테이블은 **응답이 돌아가는 경로까지 결정**한다. EC2 내부에는 사설 IP만 보일 수 있고 IGW가 공인 IP와 사설 IP의 매핑을 담당한다.

## 3. 네트워크 콘솔 시연

### 3-1. VPC와 서브넷

- AWS 검색 → VPC → Your VPCs(VPC) → `c31-vpc`.
- 확인: Name, VPC ID `vpc-009a59dd098f1d684`, 10.0.0.0/16, 기본 VPC 아님(No).
- 왼쪽 Subnets → `c31-subnet-public`.
- 확인: subnet ID `subnet-0bf9110e616e353f6`, VPC 연결, 10.0.1.0/24, AZ `ap-southeast-2a`, Auto-assign public IPv4 활성.
- 태그 `Project=codyssey-3-1`, `Name=c31-...`를 확인해 다른 프로젝트와 구분한다.

설명 포인트: /16의 총 주소 수는 65,536개, /24는 256개이며 일반 AWS IPv4 서브넷은 5개 예약 주소 때문에 251개를 사용할 수 있다. /24 서브넷은 /16 VPC 범위에 속해야 한다. Subnet은 AZ 하나에 속한다.

### 3-2. IGW와 Route Table

- VPC → Internet Gateways → `c31-igw`, ID `igw-0f293dd6f49b2b7b6`.
- 정확히 c31-vpc에 연결됐는지 Attached 상태 확인.
- VPC → Route Tables → `c31-rt-public` → Routes 탭.

| 목적지 | 대상 | 확인 |
|---|---|---|
| 10.0.0.0/16 | local | VPC 내부 통신 |
| 0.0.0.0/0 | igw-0f293dd6f49b2b7b6 | 외부 목적지 기본 경로 |

- Subnet Associations 탭에서 `subnet-0bf9110e616e353f6`가 **명시적으로 연결**되어 있는지 확인한다. 경로를 만든 것만으로는 부족하다.

설명 포인트: 퍼블릭 서브넷의 기준은 IGW에 대한 기본 경로다. EC2 자체도 공인 IP가 필요하다. 기본 경로가 없으면 인터넷 응답을 보낼 경로가 없어 시간 초과가 날 수 있다.

### 3-3. SG

- EC2 → Security Groups → `c31-sg-web`, ID `sg-09bf4c5111ab04d9a`.
- Inbound rules에 두 개만 있는지 확인:
  - TCP 80, 0.0.0.0/0: 모든 사용자가 웹 접속.
  - TCP 22, 사용자 공인 IPv4/32: 관리자 SSH 제한.
- 실제 SSH IP 값은 공개 자료에 가리지 않은 채 올리지 않는다. 0-65535 또는 전체 트래픽 규칙이 없음을 강조한다.
- EC2의 Security 탭에서 실제 이 SG가 붙었는지도 확인.
- Outbound rules: 기본 아웃바운드 허용으로 패키지 설치와 인터넷 연결 가능. SG는 stateful이므로 이미 허용한 요청의 응답에는 별도 반대 방향 규칙이 필요하지 않다.

## 4. IAM 시연 — 관리 권한과 데이터 접근의 차이

- AWS 검색 → IAM → Roles → `c31-lab-execution` → Permissions.
- 연결된 정책: `CloudLabLeastPrivilegePolicy` 1개. 인라인 정책 없음(실제 재조회).
- 정책 이름을 열고 JSON에서 두 Statement를 보여 준다.
  - `CloudLabEC2ReadOnly`: ec2:Describe*
  - `CloudLabInfrastructure`: VPC·Subnet·IGW·Route Table·SG·KeyPair·Run/Terminate·Tag 등 실습에 필요한 EC2/VPC 액션.
  - 두 Statement의 `aws:RequestedRegion=ap-southeast-2`.
  - AdministratorAccess 및 S3/RDS/IAM 등 무관 서비스 Allow가 없음.
- `Resource: "*"`가 포함되므로 리소스 개별 제한까지 완전히 최적화한 정책은 아니다. 이번에는 액션과 리전을 제한했고, 다음 단계는 필요한 API가 지원하는 범위에서 프로젝트 태그 및 리소스 ARN으로 더 좁히는 것이라고 설명한다.
- 최초 로그인된 `AccountFullAccessRole`는 역할 준비와 비용관리/조회에 사용됨. 실제 AWS 인프라 생성은 `assumed-role/c31-lab-execution/c31-deploy`로 전환한 STS 세션에서 수행했다. Root 로그인은 하지 않았다.
- 간편 가입에서는 기존 IAM 사용자의 콘솔 비밀번호 로그인 대신 프로젝트 관리 역할 + CloudShell에서 제한 역할 전환을 사용했다. ARN 증빙과 실제 정책 조회는 [iam-policy-evidence.txt](iam-policy-evidence.txt), [deployment-evidence.txt](deployment-evidence.txt)를 열어 보여준다.

**주의:** 현재 콘솔 자체가 제한 역할로 로그인된 것처럼 말하지 않는다. 이전 실제 STS 주체로 인프라 API를 실행했다는 증거를 보여주는 것이 핵심이다.

## 5. EC2 및 실제 쉘 시연

### 5-1. EC2 설정

EC2 → Instances → `c31-ec2-web` (i-0a069085f720f56f9) → Details / Networking / Storage / Security 탭.

- Instance type: t3.micro (Free Tier eligible 확인 당시)
- AMI: ami-0c5e8bea0a74ea394, Amazon Linux 2023
- AZ: ap-southeast-2a, c31-vpc 및 c31-subnet-public
- Public IPv4: 3.25.111.159, Private IPv4: 10.0.1.4
- Storage: gp3 8 GiB, encrypted, Delete on termination = true.
- Status checks: Instance 및 System 정상.

### 5-2. SSH 접속 (내 PC PowerShell)

다음 명령은 나의 로컬 PC에서 실행한다. 기존 로컬 개인 키를 사용하되 파일 내용은 열거나 공유하지 않는다. 접속 IP가 바뀌었다면 아래 변수만 수정한다.

```powershell
$ip = '3.25.111.159'
$key = "$HOME\Downloads\c31-web-key.pem"
ssh -i $key "ec2-user@$ip"
```

실습 PC에서는 최초 접속에 기록한 서버 host key를 사용한다. 최초 접속 화면에서 새 host key 확인이 필요한 경우 신뢰할 수 있는 EC2 호스트 키 자료와 대조한다. 호스트 키가 변경됐다는 경고가 나면 무시하지 않는다.

### 5-3. SSH 접속한 EC2 안에서 실행

아래 명령은 **SSH 로그인 후 EC2 내부**에서 실행한다. 설치나 설정을 변경하지 않는 조회 명령이다.

```bash
hostname
systemctl is-active nginx
sudo nginx -t
sudo ss -tlnp | grep ':80'
curl -i http://localhost/
curl -i http://localhost/health
curl -I https://example.com/
```

| 명령 | 정상 판정 | 실제 확인 |
|---|---|---|
| hostname | 해당 인스턴스의 사설 IP 이름 | ip-10-0-1-4.ap-southeast-2.compute.internal |
| systemctl | active | active |
| nginx -t | syntax OK / test successful | 성공 |
| ss | 0.0.0.0:80 LISTEN | 성공 |
| localhost / | 200 OK | 200 재검증 |
| localhost /health | 200 OK와 OK | 성공 |
| example.com | HTTPS 요청 200 | GET으로 200 재검증 |

가이드에서는 내부 웹 서버 상태와 아웃바운드 통신을 별개로 보여줄 것을 권한다. 외부 웹 페이지 결과만으로 두 가지를 대신하지 않는다.

### 5-4. 외부 PC에서 확인

SSH에서 `exit`로 나온 다음 **Windows PowerShell**에서 실행하거나 브라우저로 확인.

```powershell
curl.exe -i http://3.25.111.159/health
```

또는 다른 네트워크(모바일 데이터 등)의 본인 기기에서 http://3.25.111.159/ 를 확인한다. 다른 물리 네트워크의 추가 검증은 아직 수행하지 않았으므로 그 자리에서 직접 확인할 때만 성공으로 기록한다.

![실제 외부 브라우저 캡처](http-success.png)

- 기본 제출 방식 A: 브라우저에서 http://3.25.111.159/ 접속. 위 실제 화면과 제목이 증빙.
- 추가 방식 B: /health에서 HTTP 200 및 본문 OK. 자동 확인에도 적합.
- 평문 HTTP 교육용 서버이므로 개인 자료나 로그인 정보를 입력하지 않는다.

## 6. 트러블슈팅 시연 (실제로 발생한 사례)

[troubleshooting.md](troubleshooting.md)를 열고 다음 두 사례 중심으로 설명한다.

**사례 1: 초기 웹 연결 거부**
1. Chrome에서 ERR_CONNECTION_REFUSED가 나왔다.
2. 서버까지의 연결이 거부됐으므로 SG를 전부 열기보다 실제 80 포트 상태가 먼저라는 가설을 세웠다.
3. SSH에서 cloud-init이 running이고 nginx가 inactive임을 확인했다. 설치 로그에 dnf 진행 상태가 있었다.
4. 초기화가 끝날 때까지 기다린 뒤 nginx active, 설정 검사, 80 LISTEN, localhost와 외부 200을 검증했다.
5. EC2 Running과 웹 애플리케이션 준비 완료를 별도로 판단한다.

**사례 2: SSH 키 권한**
1. OpenSSH가 `UNPROTECTED PRIVATE KEY FILE` / `Permission denied (publickey)`를 반환.
2. 네트워크가 아닌 키 파일 권한 문제라는 가설을 세웠다.
3. 로그가 추가 그룹 ACL을 구체적으로 지목함.
4. 기존 키의 파일 권한을 현재 사용자 읽기로만 제한하여 수정.
5. SSH 성공. 이후 키를 공유/커밋하지 않도록 주의.

평가 중 실제 서버를 일부러 중지하거나 라우팅을 삭제할 필요는 없다. 보고서에 기록된 실제 장애를 근거로 설명한다. 연습용 장애 주입이 별도로 요구되면 담당자와 별도 실습 범위를 정한 후 진행한다.

## 7. 비용 및 정리

- AWS Settings → 청구: 구축 당시 Free Plan, 잔액 $99.67, 미수금 $0.00 확인. 해당 수치는 시점 자료이며 평가 때 현재 값을 새로 조회한다.
- AWS Budgets → `c31-zero-spend` 확인: $0.01 초과 시 이메일 알림, 크레딧 차감 전 사용량 감시(IncludeCredit=false).
- 예산 알림은 경고이지 하드 차단이 아니다.
- 생성한 리소스만 Project 태그 및 이름 c31, 기록 ID로 추적한다.
- 평가 마지막에는 [cleanup-checklist.md](cleanup-checklist.md) 기준으로 실제 정리를 실시하고 증거를 남긴다. 서비스가 더 이상 접속되지 않을 수 있으므로 **라이브 시연을 모두 끝낸 뒤** 실행한다.

## 8. 혹시 평가 전에 서버를 정리한 경우: 재구축 메모

같은 Free Plan 리전에서 평가 승인 조건으로만 한 번 재구축한다. 기존 프로젝트 리소스는 유지한다. 아래는 설계를 다시 이해하기 위한 순서며 현재 실행 중인 서버를 복제하라는 뜻이 아니다.

| 순서 | 만들 것 | 설정 |
|---|---|---|
| 1 | VPC | 10.0.0.0/16, 기본 VPC 아님, Project 태그 |
| 2 | Subnet | 10.0.1.0/24, ap-southeast-2a, IPv4 자동 할당 |
| 3 | IGW / Route | IGW attach, 별도 Route Table에 local 및 0.0.0.0/0 → IGW, subnet 명시 연결 |
| 4 | SG | HTTP 80 전체, SSH 22 내 공인 IPv4/32 |
| 5 | EC2 1대 | Free Tier 적격 micro, Amazon Linux 2023, 새 실습 VPC/서브넷/SG, gp3 8 GiB, 자동 삭제, 공인 IPv4 활성, 키를 안전 보관 |
| 6 | 설치 | SSH 접속 후 공식 AL2023 패키지로 nginx 설치, 아래 서비스 활성화 |
| 7 | 확인 | nginx 문법, service active, LISTEN, localhost 200, outbound 200, 외부 A/B |
| 8 | 기록 | 새 Public IP 및 리소스 ID로 README/증빙/체크리스트 갱신 |

새 인스턴스 설치 예시 (이미 구축된 서버에서는 반복하지 않아도 됨):

```bash
sudo dnf install -y nginx
printf '%s\n' '<html><body><h1>Codyssey B3-1 | Nginx is running</h1></body></html>' | sudo tee /usr/share/nginx/html/index.html
printf 'OK\n' | sudo tee /usr/share/nginx/html/health
sudo nginx -t
sudo systemctl enable --now nginx
```

## 마무리 멘트

> 이 실습 환경은 기본 VPC를 재사용하지 않고 격리된 VPC와 퍼블릭 서브넷을 따로 구성했습니다. 라우팅, SG, 공인 IP, Nginx의 실제 연결을 단계별로 확인했고, SSH 키 오류와 설치 대기 문제도 로그를 기반으로 좁혀 해결했습니다. 과제 요금제 제약 때문에 시드니 리전을 사용했으며, 시연이 끝나면 이번 과제 리소스만 종료·삭제하고 증거를 남기겠습니다.

모든 질문은 [evaluation-qa.md](evaluation-qa.md)에서 미리 연습하고, 실제 평가자가 요구하는 작업을 직접 수행하면서 설명한다.

