# Codyssey B3-1 — 웹 인프라 구축

> AWS Free Plan 계정에서 사용 가능한 시드니 리전(`ap-southeast-2`)에 웹 서비스 인프라를 구축하고 Nginx 외부 접속을 검증했다. **2026-12-12 00:37 KST에 과제용 주요 리소스의 정리 후 조회를 완료했다.** 서울 리전 대신 시드니를 사용한 것은 계정의 리전 제약에 따른 대체 진행이었다.

## 프로젝트 상태

| 항목 | 상태 |
|---|---|
| VPC·서브넷·인터넷 게이트웨이·라우팅 구성 | 구축 및 삭제 전 검증 완료 |
| 보안 그룹 및 최소 권한 IAM 구성 | 구축 및 삭제 전 검증 완료 |
| EC2·EBS·Nginx 배포 | 구축 및 삭제 전 검증 완료 |
| 외부 HTTP·SSH·내부 및 아웃바운드 검증 | 삭제 전 정상 응답 확인 |
| 실습용 리소스 정리 | **2026-12-12 00:37 KST 기준 AWS CLI 조회 검증 완료** |
| 현재 웹 서버 접속 | **불가 — EC2 종료 및 리소스 정리 완료** |

> 이전에 사용한 공인 IP와 HTTP 응답은 **삭제 전 기록**이다. 현재 운영 중인 서버나 접속 가능한 URL이 아니다.

## 1. 구축 환경 및 아키텍처

![인프라 아키텍처](docs/architecture.png)

| 항목 | 구축 당시 설정 |
|---|---|
| AWS 리전/AZ | `ap-southeast-2` / `ap-southeast-2a` |
| VPC | `c31-vpc` (`10.0.0.0/16`) |
| Public Subnet | `c31-subnet-public` (`10.0.1.0/24`) |
| 라우팅 | `10.0.0.0/16 → local`, `0.0.0.0/0 → c31-igw` |
| EC2 | `c31-ec2-web`, `t3.micro`, Amazon Linux 2023 |
| EBS | 암호화된 `gp3` 8 GiB, EC2 종료 시 삭제 설정 |
| 웹 서버 | Nginx, TCP 80, 정적 페이지 및 `/health` |
| 관리 권한 | 전용 IAM Role `c31-lab-execution`과 `CloudLabLeastPrivilegePolicy` |
| 외부 IP | `3.25.111.159` (삭제 전 검증 당시 주소; 현재 사용 불가) |

### 보안 그룹 인바운드 규칙

| 포트 | 허용 대상 | 설정 이유 |
|---|---|---|
| TCP 80 | `0.0.0.0/0` | 외부 웹 접속 허용 |
| TCP 22 | 사용자 공인 IPv4 `/32` | SSH 접근 제한 |
| 그 외 | 허용하지 않음 | 불필요한 접근 최소화 |

구축 당시 IAM 정책은 시드니 리전의 필요한 EC2/VPC 작업 중심으로 구성했고, `AdministratorAccess`와 S3/RDS 권한은 부여하지 않았다. 일부 작업에 `Resource=*`가 사용되어 리소스 수준 제한은 개선 여지가 있다. [삭제 전 IAM 조회 증빙](docs/iam-policy-evidence.txt)

## 2. 삭제 전 정상 작동 검증

EC2와 Nginx가 실행 중이던 시점에 다음 항목을 확인했다.

- 외부 브라우저에서 Nginx 페이지 문구 `Codyssey B3-1 | Nginx is running` 표시
- 외부 `GET /health`: HTTP `200 OK`, 응답 본문 `OK`
- SSH 접속, 서버 호스트명 확인 및 Nginx 실행 상태 확인
- EC2 내부 `GET /health`: HTTP `200 OK`
- EC2에서 외부 HTTPS 요청: HTTP `200`

![삭제 전 외부 웹 접속](docs/http-success.png)

[삭제 전 AWS 화면 13장 및 설명](docs/cleanup-before.md) · [삭제 직전 HTTP·SSH 재검증 로그](docs/cleanup-evidence/14-before-live-check.txt) · [기존 서버 조회 기록](docs/deployment-evidence.txt)

## 3. 실습 리소스 정리 및 삭제 후 검증

**검증 시각: 2026-12-12 00:37 KST / 조회 리전: `ap-southeast-2`**

아래 결과는 각 실습 리소스의 **정확한 ID 또는 이름**을 대상으로 실행한 AWS CLI의 실제 응답이다. `NotFound` 및 `NoSuchEntity`는 해당 대상이 조회되지 않았음을 뜻한다. 전체 계정의 모든 리소스가 제거되었다는 의미는 아니다.

| 항목 | 정리 후 실제 조회 결과 | 판단 |
|---|---|---|
| EC2 `c31-ec2-web` | 콘솔에서 `종료됨(Terminated)` 확인; 이후 인스턴스 조회 `[]` | 종료 및 목록에서 미조회 |
| EBS `vol-0c5b645c976e061b0` | `InvalidVolume.NotFound` | 대상 볼륨 미존재 |
| Elastic IP | 리전 조회 `[]` | 할당 없음 |
| Internet Gateway `c31-igw` | `InvalidInternetGatewayID.NotFound` | 대상 미존재 |
| VPC `c31-vpc` | `InvalidVpcID.NotFound` | 대상 미존재 |
| Public Subnet | `InvalidSubnetID.NotFound` | 대상 미존재 |
| Route Table | `InvalidRouteTableID.NotFound` | 대상 미존재 |
| Security Group | `InvalidGroup.NotFound` | 대상 미존재 |
| Key Pair `c31-web-key` | `InvalidKeyPair.NotFound` | 대상 미존재 |
| IAM Role `c31-lab-execution` | `NoSuchEntity` | 대상 미존재 |

### 삭제 후 증빙

| 파일 | 증빙 내용 |
|---|---|
| [01-after-ec2.png](docs/cleanup-after-evidence/01-after-ec2.png) | EC2 종료 화면 |
| [02-after-vpc.png](docs/cleanup-after-evidence/02-after-vpc.png) | 대상 VPC 검색 결과 없음 |
| [03-after-billing.png](docs/cleanup-after-evidence/03-after-billing.png) | 촬영 시점의 크레딧 및 청구 예상 현황 |
| [04-after-cleanup-verification.txt](docs/cleanup-after-evidence/04-after-cleanup-verification.txt) | EC2, EBS, EIP, IGW, VPC, Subnet, Route Table, SG, Key Pair, IAM Role CLI 원본 조회 결과 |

> 비용 화면은 촬영 당시의 **예상 사용량과 잔여 크레딧**을 보여주며 최종 확정 청구액은 아니다. 다른 프로젝트의 EC2, 기본 VPC, 기존 IAM 사용자·정책은 정리 대상이 아니었다. 이번 조회 자료는 로컬 PC에 남은 SSH 개인 키의 삭제 여부까지 확인하지 않는다.

## 4. 제출 문서 및 평가 자료

- [전체 구축 보고서 — Notion용](codyssey3-1-aws-report.md)
- [아키텍처 다이어그램](docs/architecture.png)
- [트러블슈팅 보고서](docs/troubleshooting.md)
- [삭제 전 실습 화면 증빙](docs/cleanup-before.md)
- [삭제 전 작성된 정리 계획 및 체크리스트](docs/cleanup-checklist.md) — **과거 상태 기록으로, 최신 실제 정리 결과는 위 표와 CLI 로그 참조**
- [기존 명세 충족 검토](docs/requirements-audit.md) — **삭제 전 기준으로 작성된 문서**
- [5분 핵심 요약](docs/quick-reference.md)
- [평가용 미니 실습 6개](docs/evaluation-practice.md)
- [기존 평가 시연 가이드](docs/evaluation-demo.md) — **서버 종료 전 작성된 자료**
- [예상 질문 28개 및 답변](docs/evaluation-qa.md)
- [평가 실습 조회 기록](docs/evaluation-practice-evidence.txt)

> **참고:** 기존 시연 자료와 일부 보고서는 서버가 실행 중이던 시점에 작성되었다. 따라서 해당 문서의 ‘실행 중’, ‘삭제 보류’, ‘평가 당일 접속’ 문구는 당시 상황을 나타낸다. 현재 상태는 이 README의 삭제 후 CLI 검증 결과를 기준으로 확인한다.

이 프로젝트는 HTTP 기반의 교육용 인프라 실습이며, 개인 정보 입력용 서비스가 아니다. 공개 저장소에 AWS 비밀 키, SSH 개인 키 및 개인 관리 IP를 포함하지 않는다.
