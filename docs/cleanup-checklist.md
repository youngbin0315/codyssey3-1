# Codyssey B3-1 — 리소스 정리 체크리스트

## 현재 상태 (2026-12-10)

사용자가 웹 서버를 잠시 실행 상태로 유지하기로 했으므로 삭제를 진행하지 않았다. 서버 접속 검증은 완료했다. 다음 정리는 신규 c31 실습 리소스에만 적용한다. 기존 IAM 사용자 및 정책, 기본 VPC, 기존 챗봇 EC2는 보존한다.

| 순서 | 항목 | ID / 이름 | 상태 |
|---:|---|---|---|
| 1 | EC2 종료(Terminate) | i-0a069085f720f56f9 | 실행 중 / 미정리 |
| 2 | EBS 자동 삭제 확인 | vol-0c5b645c976e061b0 | gp3 8GiB, 종료 시 삭제 설정 / 미정리 |
| 3 | Elastic IP | 없음 | 할당 0 확인 |
| 4 | NAT Gateway | 없음 | 과제 VPC에서 0 확인 |
| 5 | Key Pair | c31-web-key | 미정리 |
| 6 | 보안 그룹 | sg-09bf4c5111ab04d9a | 미정리 |
| 7 | 라우팅 연결 | rtbassoc-08bc521991fefe56b | 미정리 |
| 8 | Route Table | rtb-015957e993c2f300d | 미정리 |
| 9 | IGW 분리 및 삭제 | igw-0f293dd6f49b2b7b6 | 미정리 |
| 10 | Subnet | subnet-0bf9110e616e353f6 | 미정리 |
| 11 | VPC | vpc-009a59dd098f1d684 | 미정리 |
| 12 | IAM 전용 역할 및 정책 연결 제거 | c31-lab-execution | 미정리 (기존 CloudLabLeastPrivilegePolicy 보존) |
| 13 | 로컬 SSH 키 | Downloads/c31-web-key.pem | 현재 사용자 읽기 전용, 향후 정리 필요 |
| 14 | CloudShell 임시 SSH 개인 키 | /tmp/c31-web-key.pem | 복사본 삭제 확인 |
| 15 | AWS Budget | c31-zero-spend | 비용 안전장치, 사용자 승인으로 유지 |
| 16 | Free Plan 및 크레딧 | $99.67 잔액, 미수금 $0.00 | 확인함; 과금 집계 지연 가능 |

실습 서버 실행 중에는 EC2, EBS, 공인 IPv4 관련 사용분이 크레딧에서 차감될 수 있다. 과제 정리 완료 판정에는 실제 EC2 terminated, EBS 삭제, EIP 미할당, IGW·VPC 삭제 조회 증빙이 필요하다. 이 시점에는 해당 증빙을 성공으로 표시하지 않는다.

## 평가 종료 후 남길 확인 증빙 (아직 실행하지 않음)

| 항목 | 확인 방법 | 정리 완료 시간 (KST) | 실제 근거 파일 |
|---|---|---|---|
| EC2 | 인스턴스 목록에서 위 ID의 terminated 상태 | 미실시 | 미수집 |
| EBS | EC2 → Volumes에서 위 ID 없음, c31 미사용 볼륨 없음 | 미실시 | 미수집 |
| EIP | EC2 → Elastic IPs의 대상 없음 | 미사용 확인 (21:57 KST) | evaluation-practice-evidence.txt |
| IGW | VPC → Internet Gateways에 c31-igw 없음 | 미실시 | 미수집 |
| VPC/Subnet/Route | c31-vpc 및 관련 리소스 ID가 없는 상태 | 미실시 | 미수집 |
| 추가 점검 | c31 Project 태그 재조회, 기존 챗봇·기본 VPC 보존 확인 | 미실시 | 미수집 |
| 비용 | 당일 및 다음 날 Billing 조회, 필요하면 Cost Explorer에서 실습 항목 확인 | 미실시 | 미수집 |

리소스는 2026-12-10에 생성됐다. EBS attach 시각은 실제 출력을 기준으로 21:32:25 KST이며 나머지 자원 생성 시각은 분 단위로 별도 기록하지 않았다. 종료/삭제 시간을 추정해 적지 말고 실제 삭제 및 조회 뒤 채운다.
