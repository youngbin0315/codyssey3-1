# Codyssey B3-1 — 웹 인프라 구축

> Free Plan 프로젝트의 가용 리전(시드니)에서 실제 배포하고 2026-12-10 21:49 KST에 동작을 재검증했다. 서울 리전 명세는 대체 진행 승인 사항이다. 리소스는 사용자 요청으로 실행 상태 유지 중이며 정리 완료는 아직 하지 않았다. 평가 직전 새로운 IP와 상태를 확인하고, 평가 후 정리를 마치면 이 주소는 접속할 수 없게 된다.

## 평가 당일 바로 시작하기

1. **[5분 핵심 요약](docs/quick-reference.md)**: 콘솔 순서, SSH/HTTP 명령, 설명 포인트
2. **[미니 실습 6개](docs/evaluation-practice.md)**: 수행 절차 및 실제 검증 결과
3. **[시연 가이드](docs/evaluation-demo.md)**: 8~12분 전체 시연
4. **[예상 질문 28개](docs/evaluation-qa.md)**: 원리와 답변 대비
5. **[명세 충족 검토](docs/requirements-audit.md)** 및 **[정리 체크리스트](docs/cleanup-checklist.md)**: 완료/미완료 항목 확인

> 주소는 HTTP입니다(HTTPS 아님). 2026-12-10 22:02 KST에 루트 및 /health 200 OK를 재확인했습니다. 평가 시점에는 실제 EC2 Public IPv4와 상태를 다시 확인하세요.

## 외부 접속 검증

- **선택 방식 A (기본 제출):** 브라우저에서 http://3.25.111.159/ 접속 → 고정 문구 `Codyssey B3-1 | Nginx is running` 정상 확인.
- **추가 방식 B:** GET http://3.25.111.159/health → 실제 HTTP 200 OK, 본문 OK.
- EC2 내부 localhost 루트 및 /health 200, example.com HTTPS GET 200, Nginx active 재검증: [실제 로그](docs/live-ssh-verification.txt).

![외부 브라우저 실제 접속 증빙](docs/http-success.png)

## 구성 요약

| 항목 | 값 |
|---|---|
| 리전/AZ | ap-southeast-2 / ap-southeast-2a |
| VPC/Subnet | c31-vpc 10.0.0.0/16 / c31-subnet-public 10.0.1.0/24 |
| 라우팅 | 서브넷 명시 연결, local 및 0.0.0.0/0 → c31-igw |
| EC2 | c31-ec2-web, t3.micro, Amazon Linux 2023 (ami-0c5e8bea0a74ea394) |
| EBS | gp3 8 GiB, 암호화, 종료 시 삭제 |
| 서비스 | Nginx 80, 정적 index 및 /health |
| 공개 IP | 3.25.111.159 (검증 당시) |
| 관리 권한 | c31-lab-execution Role과 CloudLabLeastPrivilegePolicy |

### Security Group 규칙

| 인바운드 | 소스 | 이유 |
|---|---|---|
| TCP 80 | 0.0.0.0/0 | 웹 서비스 공개 |
| TCP 22 | 사용자 공인 IPv4/32 | SSH 관리자를 제한 |
| 기타 포트 | 허용하지 않음 | 불필요한 네트워크 접근 방지 |

IAM 정책은 시드니 리전의 EC2/VPC 조회와 인프라 생성/수정/연결/정리 액션만 허용하고 AdministratorAccess, S3/RDS 등의 액션을 포함하지 않는다. Resource=*인 부분은 더 세밀한 리소스 수준 정책으로 향후 개선할 수 있다. 실제 Role 및 정책 조회: [증빙](docs/iam-policy-evidence.txt).

## 제출물 및 평가 준비 자료

- [전체 Notion용 구축 보고서](codyssey3-1-aws-report.md)
- [아키텍처 다이어그램](docs/architecture.png)
- [트러블슈팅 보고서](docs/troubleshooting.md)
- [리소스 정리 체크리스트](docs/cleanup-checklist.md) (현재 삭제 보류)
- [실제 AWS 자원 조회 증빙](docs/deployment-evidence.txt)
- [실제 IAM 정책 조회 증빙](docs/iam-policy-evidence.txt)
- [평가 당일 시연 순서와 명령어](docs/evaluation-demo.md)
- [예상 질문 및 답변](docs/evaluation-qa.md)
- [원래 명세·PDF 가이드 충족 검토](docs/requirements-audit.md)

계정 ID, 실제 사용자 공인 IP, SSH 개인 키, AWS 액세스 키는 공개 제출 자료에 포함하지 않는다. 이 서비스는 평문 HTTP를 사용하는 교육용 웹 서비스이며 개인 정보 입력 용도가 아니다.

### 평가 실습 추가 자료

- [직접 실행하는 6가지 평가용 미니 실습](docs/evaluation-practice.md)
- [실제 AWS 실습 조회 및 권한 모의평가 로그](docs/evaluation-practice-evidence.txt)

