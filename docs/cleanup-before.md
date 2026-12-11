# Codyssey B3-1 — 삭제 전 실제 화면 증빙

- 촬영일: 2026-12-11 KST (Sydney, ap-southeast-2). 기존 캡처를 브라우저 렌더링 단계에서 직접 저장한 **3360×2160 원본 PNG**로 다시 촬영·교체했다. 각 사진은 필요한 부분만 잘라내었고 확대 보간/AI 보정 없이 원래 픽셀을 보존했다. GitHub 미리보기보다 선명한 원본은 개별 사진을 열고 Download raw file을 이용하면 된다.
- AWS 콘솔에서 기존 실습 자원의 ID 및 상태를 다시 조회했다. 외부 브라우저에서도 웹 페이지가 실제 로딩되는 것을 재확인했다.
- 공개 저장소 제출을 위해 스크린샷의 주소 표시줄(계정 ID), 계정 식별 정보, SSH 관리자 IP 및 다른 프로젝트 자원은 잘라내거나 가렸다. 리소스 상태, 설정 및 응답은 수정하지 않았다.
- 이전 SSH/HTTP 실제 명령 출력: [live-ssh-verification.txt](live-ssh-verification.txt). TXT는 실행 당시 기록이며 실시간 접속 화면이 아니다.

| 번호 | 실습 | 실제 캡처 | 확인 내용 |
|---:|---:|---|---|
| 01 | 3 | [EC2 상세](cleanup-evidence/01-before-ec2.png) | c31-ec2-web, Running, t3.micro, Public IP, VPC/Subnet |
| 02 | 3 | [EBS 상세](cleanup-evidence/02-before-ebs.png) | c31-ebs-root, gp3 8GiB, 사용 중, 대상 EC2 연결 |
| 03 | 6 | [Elastic IP](cleanup-evidence/03-before-eip.png) | Sydney에서 할당된 EIP 없음 |
| 04 | 1 | [VPC 상세](cleanup-evidence/04-before-vpc.png) | c31-vpc, Available, 10.0.0.0/16, 기본 VPC 아님 |
| 05 | 1 | [VPC 리소스 맵](cleanup-evidence/05-before-resource-map.png) | VPC → 서브넷 → 라우팅 테이블 → IGW 연결 |
| 06 | 1 | [IGW](cleanup-evidence/06-before-igw.png) | c31-igw, c31-vpc에 Attached |
| 07 | 1 | [Public Subnet](cleanup-evidence/07-before-subnet.png) | 10.0.1.0/24, ap-southeast-2a, 공인 IPv4 자동 할당 |
| 08 | 1 | [Route Table](cleanup-evidence/08-before-route.png) | 10.0.0.0/16 → local, 0.0.0.0/0 → IGW |
| 09 | 2 | [보안 그룹](cleanup-evidence/09-before-sg.png) | HTTP 80 전체, SSH 22 지정된 IPv4/32 |
| 10 | 4 | [외부 브라우저 접속](cleanup-evidence/10-before-http.png) | Codyssey B3-1 Nginx 페이지 실제 로딩 |
| 11 | 3 | [키 페어](cleanup-evidence/11-before-keypair.png) | c31-web-key, ED25519 |
| 12 | 5 | [전용 IAM 역할](cleanup-evidence/12-before-iam-role.png) | c31-lab-execution, CloudLabLeastPrivilegePolicy 1개 연결 |
| 13 | 3 | [EC2 연결 스토리지](cleanup-evidence/13-before-storage.png) | 볼륨 8GiB, 사용 중, 연결 및 암호화 확인 |

## 평가 핵심 화면

### 네트워크 연결
![VPC 리소스 맵](cleanup-evidence/05-before-resource-map.png)
![서브넷 라우팅](cleanup-evidence/08-before-route.png)

### 보안 그룹
![인바운드 규칙](cleanup-evidence/09-before-sg.png)

### EC2 및 외부 접속
![EC2 실행 상태](cleanup-evidence/01-before-ec2.png)
![외부 웹 페이지](cleanup-evidence/10-before-http.png)

> 다음 단계: 정리 결과는 실제 삭제가 확인된 이후 별도 기록한다. 생성하지 않았던 EIP는 미할당 상태를 확인하며 임의로 EIP를 생성하지 않는다.

## 삭제 직전 실제 재검증 (2026-12-11 22:03 KST)

최신 [외부 HTTP·SSH 실제 명령 출력](cleanup-evidence/14-before-live-check.txt)을 추가했다.

- 외부 GET /health: HTTP 200 OK, 본문 OK.
- SSH: 실제 서버 hostname, Nginx active, Nginx 설정 검사 성공.
- EC2 내부 GET /health: HTTP 200 OK, 본문 OK.
- EC2 아웃바운드 GET: HTTP 200.

