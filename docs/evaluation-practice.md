# Codyssey B3-1 | 직접 해 보는 평가용 미니 실습

실제 구축된 서버를 평가자 앞에서 검증하는 **6개 실습**이다. 모든 조회 및 요청은 기존 자원을 변경하지 않고 먼저 실행해 보았다.

- AWS 설정 조회: 2026-12-10 21:57:54 KST부터 실제 제한 Role로 실행
- SSH 및 HTTP: 2026-12-10 21:49:09~21:49:10 KST 실제 실행
- 결과: 실습 1~6 정상, 실제 종료/삭제는 사용자가 실행 유지 요청으로 보류
- [실제 AWS 미니 실습 출력](evaluation-practice-evidence.txt) / [실제 SSH·HTTP 출력](live-ssh-verification.txt)

## 실습 1. 네트워크 경로 확인 (2분) — 통과

**목표:** 퍼블릭 서브넷인 이유를 눈으로 확인한다.

1. AWS 콘솔에서 VPC → Your VPCs → c31-vpc.
2. Subnets → c31-subnet-public.
3. Internet Gateways → c31-igw.
4. Route Tables → c31-rt-public → Routes 및 Subnet associations 탭.

| 확인 항목 | 실제 결과 |
|---|---|
| VPC CIDR, 기본 VPC 여부 | 10.0.0.0/16, Default=false |
| Subnet CIDR/AZ | 10.0.1.0/24, ap-southeast-2a |
| 공인 IPv4 자동 할당 | true |
| IGW 연결 VPC | vpc-009a59dd098f1d684, available |
| 로컬 경로 | 10.0.0.0/16 → local, active |
| 기본 경로 | 0.0.0.0/0 → igw-0f293dd6f49b2b7b6, active |
| Subnet 연결 | subnet-0bf9110e616e353f6, associated |

**평가 질문:** Route Table에 경로만 추가하고 subnet 연결을 누락하면?  
**답변 포인트:** 다른 라우팅 표가 적용될 수 있으므로 실제 연결까지 확인해야 한다.

## 실습 2. 보안 그룹 최소 포트 확인 (1분) — 통과

1. EC2 → Security Groups → c31-sg-web.
2. Inbound rules의 행 개수와 소스 범위를 확인.
3. EC2 상세 → Security에서 해당 SG가 실제 인스턴스에 붙어 있는지 확인.

실제로 조회한 인바운드 2개:

| 포트 | 허용 소스 | 판정 |
|---:|---|---|
| 80/TCP | 0.0.0.0/0 | 공개 웹 서비스 |
| 22/TCP | 사용자 공인 IPv4/32 | 한 IPv4만 SSH |
| 기타 | 허용 규칙 없음 | 통과 |

**평가 질문:** 왜 22는 전체 인터넷에 열면 안 되는가?  
**답변 포인트:** 관리 접근이 불필요하게 노출되므로 소스 IPv4 하나 및 키 인증으로 제한한다.

## 실습 3. EC2와 EBS 확인 + SSH 접속 (2분) — 통과

1. EC2 → Instances → c31-ec2-web.
2. Running, t3.micro, Public IPv4, 해당 VPC/Subnet을 확인한다.
3. Storage → 볼륨은 gp3 8 GiB, 암호화, 삭제 시 제거 설정을 확인한다.
4. Windows PowerShell에서 아래를 실행한다. IP가 바뀌었다면 EC2 콘솔에서 확인한 현재 주소로 갱신한다.

```powershell
$ip = '3.25.111.159'
$key = "$HOME\Downloads\c31-web-key.pem"
ssh -i $key "ec2-user@$ip"
```

실제 조회: EC2 running, t3.micro, public 3.25.111.159, private 10.0.1.4, EBS gp3 8 GiB encrypted=true, in-use. 실제 SSH 접속 후 hostname은 ip-10-0-1-4.ap-southeast-2.compute.internal이었다.

**평가 질문:** 키 내용을 보여 달라고 하면?  
**답변 포인트:** 키 내용 대신 성공한 SSH 세션과 계정명을 보여준다. 개인키는 절대 공개하지 않는다.

## 실습 4. Nginx 내부·외부·아웃바운드 확인 (2분) — 통과

SSH에 로그인해 있는 EC2에서 실행:

```bash
systemctl is-active nginx
sudo nginx -t
sudo ss -tlnp | grep ':80'
curl -i http://localhost/
curl -i http://localhost/health
curl -sS -o /dev/null -w '%{http_code}\n' https://example.com/
```

실제 결과:

```text
NGINX: active
LOCAL_ROOT: 200
LOCAL_HEALTH: HTTP/1.1 200 OK, OK
OUTBOUND: 200
```

SSH에서 `exit`한 후 PC에서:

```powershell
curl.exe -i http://3.25.111.159/health
```

실제 외부 결과:

```http
HTTP/1.1 200 OK
Server: nginx/1.30.8
Content-Length: 3

OK
```

브라우저 방식 A(기본 제출)도 http://3.25.111.159/ 에서 확인한다.

![브라우저 실제 접속 화면](http-success.png)

**평가 질문:** localhost 200은 외부도 성공한다는 뜻인가?  
**답변 포인트:** 아니다. 내부 200은 애플리케이션 상태만, 외부 200은 SG·퍼블릭 IP·라우팅을 포함한 왕복 연결을 증명한다. 외부 outbound는 EC2가 직접 외부 HTTPS 요청을 시작하는 별도 테스트다.

## 실습 5. IAM 최소 권한 검증 (2분) — 통과

AWS IAM → Roles → c31-lab-execution → Permissions에서 CloudLabLeastPrivilegePolicy를 확인한다. 이 역할만으로 만든 실제 AWS 리소스 조회가 성공했다.

다음 모의 권한 검증은 **실제 리소스를 만들지 않고 IAM 정책만 평가**했다.

| Action | 실제 Policy Simulator 결정 |
|---|---|
| ec2:DescribeVpcs | allowed |
| ec2:CreateVpc | allowed |
| s3:ListAllMyBuckets | implicitDeny |
| rds:CreateDBInstance | implicitDeny |
| iam:CreateUser | implicitDeny |

직접 시연할 때 IAM Policy Simulator에서 해당 Role 및 실습 리전 조건을 선택하고 같은 Action을 평가한다. 콘솔에서 모의 검증이 불가하면 [실제 출력](evaluation-practice-evidence.txt) 및 [실제 정책 JSON](iam-policy-evidence.txt)를 보여준다. S3·RDS 리소스를 진짜 만들거나 읽어서 권한을 테스트하지 않는다.

**평가 질문:** SG와 IAM은 각각 무엇을 통제하는가?  
**답변 포인트:** SG는 네트워크 패킷, IAM은 AWS 리소스 관리 API 권한이다. 실제 정책은 액션과 리전을 제한하며 Resource=* 부분은 세부 자원 범위로 더 개선 가능하다.

## 실습 6. 비용·정리 대상 식별 (1~2분) — 현재 상태 점검 통과, 삭제 미실시

1. AWS Settings → Billing: 현재 Free Plan 및 남은 크레딧을 확인.
2. AWS Budgets → c31-zero-spend: 월간 0.01 USD, 이메일 비용 알림 설정 확인.
3. EC2 → Elastic IPs, VPC → NAT Gateways: 실습 자원이 없는지 확인.
4. [cleanup-checklist.md](cleanup-checklist.md)를 열어 새 c31 리소스 ID만 확인.

실제 재조회:
- Elastic IP 0개.
- c31-vpc의 NAT Gateway 0개.
- c31-zero-spend, USD 0.01, MONTHLY.
- 실습 EC2는 running이므로 아직 정리 완료가 아니다.

**평가 질문:** 실습 이제 끝나면 무엇을 정리할 것인가?  
**답변 포인트:** 평가 최종 확인 이전에는 삭제하지 않는다. 종료 후 EC2 terminated와 EBS 삭제, EIP 미사용/릴리스, IGW 및 VPC 삭제의 실제 증거를 수집한다. 기본 VPC와 기존 챗봇은 건드리지 않는다.

## 스스로 채점

- [ ] 1. 네트워크 경로와 라우팅 연결을 화면으로 보여줌
- [ ] 2. HTTP·SSH 인바운드와 그 이유를 설명함
- [ ] 3. EC2 스토리지와 SSH 실제 접속을 보여줌
- [ ] 4. Nginx active, localhost 및 외부/아웃바운드 200을 재현함
- [ ] 5. IAM 허용과 비허용을 구분해 설명함
- [ ] 6. 비용 알림과 정리 대상을 설명함
- [ ] 평가 마지막에만 실제 새 실습 자원 종료/삭제하고 5종 증빙을 수집함

여섯 실습의 설정 조회 및 실제 접속 명령은 정상 확인되었다. 마지막 정리는 시연이 끝난 후 수행해야 전체 명세가 완성된다.
