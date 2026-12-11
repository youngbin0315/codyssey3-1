# B3-1 평가 직전 5분 요약

> 웹 서비스를 실행하는 과정을 지원받아 구축했고, 실제 AWS 결과와 검증 기록을 바탕으로 평가 때 직접 확인하며 설명하기 위한 개인 참고 자료입니다. 평가자에게 필요한 경우 도움받은 부분을 설명합니다.

## 1. 실습 시연 순서

| 순서 | 확인 위치/방법 | 핵심 결과 |
|---|---|---|
| 1 | VPC → Your VPCs | c31-vpc, 10.0.0.0/16, non-default |
| 2 | Subnets → c31-subnet-public | 10.0.1.0/24, ap-southeast-2a, 공인 IP 자동 할당 |
| 3 | Internet Gateways / Route Tables | c31-igw 연결; 0.0.0.0/0 → IGW; subnet association |
| 4 | EC2 → Security Groups → c31-sg-web | TCP 80 전체, TCP 22 내 공인 IP/32 |
| 5 | EC2 → Instances → c31-ec2-web | t3.micro, running, gp3 8 GiB |
| 6 | IAM → Roles → c31-lab-execution | 제한된 EC2/VPC 액션, 시드니 리전 조건 |
| 7 | SSH → Nginx 내부 검증, 외부 브라우저 | 내부 및 외부 HTTP 200, 아웃바운드 HTTPS 200 |
| 8 | AWS Billing/Budgets | Free Plan 및 크레딧, c31-zero-spend 알림 |
| 9 | 평가 종료 후 | [정리 체크리스트](cleanup-checklist.md)의 신규 실습 자원만 정리 |

## 2. 접속 시연

2026-12-10 실제 확인 주소:

- 웹: http://3.25.111.159/
- Health check: http://3.25.111.159/health

**주의:** HTTPS가 아닌 HTTP로 접속한다. 인증서 및 HTTPS는 보너스 과제로 제외했으므로 https:// 주소는 응답하지 않는다. 브라우저가 자동으로 HTTPS를 선택한다면 직접 HTTP 주소를 입력한다. 민감한 정보 입력은 하지 않는다. 주소가 현재와 다르면 AWS EC2 콘솔의 Public IPv4 주소를 다시 확인한다.

Windows PowerShell에서 SSH:

```powershell
$ip = '3.25.111.159' # 현재 EC2 Public IPv4로 갱신
ssh -i "$HOME\Downloads\c31-web-key.pem" "ec2-user@$ip"
```

EC2 내부에서 수행:

```bash
systemctl is-active nginx
sudo nginx -t
sudo ss -tlnp | grep ':80'
curl -i http://localhost/
curl -i http://localhost/health
curl -sS -o /dev/null -w '%{http_code}\n' https://example.com/
```

SSH 종료 후 PC에서:

```powershell
curl.exe -i http://3.25.111.159/health
```

기록상 Nginx active, localhost 및 아웃바운드 HTTP 200, 외부 /health HTTP 200 OK/OK 확인. 평가 당일 다시 실행해 최신 상태를 확인한다.

## 3. 핵심 설명

- **VPC와 Subnet:** VPC는 격리된 네트워크, Subnet은 그 안에서 AZ별 주소 영역.
- **라우팅과 IGW:** 서브넷에 실제 연결된 Route Table의 외부 경로가 IGW를 향해야 인터넷으로 왕복할 수 있다.
- **SG와 IAM:** SG는 네트워크 패킷 접근 제어, IAM은 AWS 리소스 관리 작업의 권한 제어다.
- **오류 대응:** 연결 거부 시 Nginx/리스닝 상태 확인, timeout이면 경로·SG·공인 IP부터 점검, SSH 인증 실패는 키와 사용자명을 확인한다.
- **리소스 정리:** Stop만 하지 말고 평가 종료 후 신규 EC2 종료/볼륨/VPC/IGW 등 실제 삭제 또는 미할당 증거를 남긴다. 기존 자원은 보존한다.

## 4. 평가자에게 설명할 예외

- 원래 명세는 서울 리전이다. AWS 간편 가입 Free Plan 프로젝트의 사용 가능 리전인 시드니로 진행 승인받았으며, 평가자의 인정 여부는 별도 확인이 필요하다.
- 서버는 평가 시연을 위해 사용자가 유지하도록 요청했다. 삭제 완료 증빙은 아직 없으며 최종 정리 시 실제 결과를 채운다.
- 서버 주소와 크레딧은 시간이 지나면 달라질 수 있으므로 평가 당일 새로 조회한다.

더 자세한 자료: [실습 6개](evaluation-practice.md) · [평가 시연 전체 순서](evaluation-demo.md) · [예상 질문 28개](evaluation-qa.md) · [명세 감사](requirements-audit.md).
