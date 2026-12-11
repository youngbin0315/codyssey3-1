# Codyssey B3-1 | 원래 과제 명세 및 PDF 가이드 충족 검토

검토일: 2026-12-10. 원래 codyssey3-1 채팅의 미션 소개·최종 결과물·기능 요구사항·제약 사항·동료평가표 및 써지 가이드(29페이지)의 사전 점검, 구현, 평가, 정리, README 항목을 대조했다.

## 결론

**기존 ZIP만으로 모든 명세를 끝냈다고 판정할 수는 없었다.** 필수 제출 파일 4종은 존재했지만 리소스 정리 완료 증빙이 없었고, README의 A/B 선택·상세 구성 요약, 내부 루트 및 아웃바운드 직접 검증, 실제 IAM 정책 내용 증빙이 부족했다.

이번 검토에서 실제 서버에 SSH로 재접속해 Nginx active, localhost 루트 200, localhost /health 200+OK, example.com HTTPS GET 200, 외부 /health 200+OK를 재확인했다. IAM Role에 연결된 정책과 실제 JSON도 조회했다. 문서와 ZIP을 보강했으므로 **구현 및 기능에 대한 증빙은 갖췄지만 정리 완료 판정은 아직 불가**하다.

서울 리전 명세는 간편 가입 Free Plan의 고정 시드니 리전으로 대체했다. 사용자의 대체 진행 승인과 평가자의 인정 여부는 구별해야 한다. 평가 시작 시 명세 원문과 다르다는 점을 설명하고 수용 여부를 확인한다.

## 1. 원래 4종 제출물 기준

| 필수 결과물 | 기존 ZIP | 보강 후 자료 | 판정 |
|---|---|---|---|
| 아키텍처 PNG/PDF | docs/architecture.png 존재 | [architecture.png](architecture.png) | 완료; VPC, CIDR, AZ, subnet, route, IGW, EC2, SG, 트래픽 흐름 및 IAM 포함 |
| 외부 접속 증빙 | README에 URL·health 정보, 브라우저 캡처 존재. 방식 A/B 명시가 부족 | README에서 A 기본, B 추가라고 명시; [http-success.png](http-success.png), [live-ssh-verification.txt](live-ssh-verification.txt) | 완료, 실제 응답 포함 |
| 문제 해결 보고서 | docs/troubleshooting.md에 실제 사례 3개 | [troubleshooting.md](troubleshooting.md) | 완료; 최소 1건 이상 증상→가설→검증→조치→결과→재발 방지 |
| 리소스 정리 체크리스트 | docs/cleanup-checklist.md 존재하나 삭제 미실시 | [cleanup-checklist.md](cleanup-checklist.md) 업데이트 | 파일 있음; **정리 완료 증빙 미완료** |

## 2. 기능 요구사항 상세 비교

| 요구사항 | 실제 근거 | 상태 |
|---|---|---|
| VPC 1개 직접 생성 | c31-vpc, 10.0.0.0/16, Default=false | 완료 |
| Public Subnet 1개 | c31-subnet-public, 10.0.1.0/24, ap-southeast-2a | 완료 |
| IGW를 VPC에 연결 | c31-igw의 Attachment=available | 완료 |
| Public Subnet Route Table 기본 경로 | 0.0.0.0/0 → IGW, subnet 명시적 association | 완료 |
| EC2 인터넷 outbound | 실제 SSH로 example.com HTTPS GET 200 (2026-12-10 21:49 KST) | 완료 (이번 추가 검증) |
| Public Subnet EC2 1대 | c31-ec2-web, t3.micro, running | 완료 |
| SSH 접속 | EC2 내부 실제 실행 명령 로그, 키 ACL 해결 사례 | 완료 |
| Nginx 설치 및 실행 | systemctl active, nginx -t 성공, 80 LISTEN | 완료 |
| EC2 내부 localhost 요청 200 | 실제 루트 / 200, /health 200+OK | 완료 (이번 추가 루트 검증) |
| HTTP 80, IPv4 전체 | c31-sg-web 실제 IpPermissions | 완료 |
| SSH 22, 사용자 IP만 | IpPermissions /32, 실제 SSH 성공 | 완료 |
| 전체 포트 허용 규칙 없음 | 인바운드 두 개만 조회 | 완료 |
| IAM 실습 사용자/Role 1개 사용 | c31-lab-execution STS 세션의 실제 ARN | 완료 |
| EC2/VPC 구성 권한만 | 조회·생성·정리 EC2 액션 및 시드니 리전 조건 | 완료 (실제 정책 조회). 리소스 단위 추가 축소는 개선 가능 |
| 관리자 정책 및 무관 서비스 금지 | 연결 정책 1개, 인라인 0개, 정책 JSON에 S3/RDS/IAM 액션 없음 | 완료 |
| A 또는 B 외부 접속 검증 | A 브라우저 실제 캡처, B 외부 GET 200+OK | 완료 |
| EC2/EBS/EIP/IGW/VPC 정리 완료 | EIP는 미사용 조회. 그 외 실제 삭제 보류 | 미완료 |
| 실습 종료 후 과금 위험 제거 | 아직 EC2 실행 중이며 EBS 및 공인 IP 유지 | 미완료 |

AWS API 원본 출력에서 실제 계정 ID와 사용자 공인 IP만 마스킹한 [deployment-evidence.txt](deployment-evidence.txt), 실제 IAM 정책 [iam-policy-evidence.txt](iam-policy-evidence.txt), 추가 실시간 검증 [live-ssh-verification.txt](live-ssh-verification.txt)를 참고한다.

## 3. 제약 사항과 PDF 가이드

| 요구 또는 가이드 | 실제 현황 | 판정 |
|---|---|---|
| Free Tier 범위 | Free Plan, t3.micro 적격 조회, 암호화된 8 GiB / gp3 | 완료; 평가 당일 잔액 갱신 |
| 사용자 지정 역할/Root 미사용 | 프로젝트 전체 권한 역할로 최초 Role 준비·비용관리, 실제 생성은 제한 STS Role, Root 로그인 없음 | 구현 완료. 간편 가입의 콘솔 인증 방식 차이 설명 필요 |
| 원래 서울 리전 | ap-southeast-2 고정 프로젝트에 사용자 승인으로 대체 | 예외 (평가자 인정 여부 확인) |
| 표준 OS, micro 인스턴스 1개, 스토리지 8~10GiB | AL2023, t3.micro, gp3 8 GiB | 완료 |
| Key Pair 안전 보관 | 교육용 키 1개 생성, 로컬 ACL 제한, CloudShell 임시 복사본 제거 | 완료 |
| 태그/이름으로 추적 | 신규 리소스 c31-*, Project=codyssey-3-1, ID 기록 | 완료 |
| Zero spend 비용 알림 | c31-zero-spend; monthly 0.01 USD; 이메일 알림 | 설정 및 조회 확인. 이메일 도달 자체 미검증 |
| AWS Root MFA 사전 확인 | Root 로그인을 요구하지 않는 간편 가입 구조. 개인 로그인 MFA 상태는 조회하지 않음 | 별도 계정 보안 점검 사항, 완료 주장 안 함 |
| 실제 장애 1건 이상 | 초기 HTTP 연결 거부 및 SSH ACL 오류, 리전 제한 포함 3건 | 완료. 의도적 장애 주입은 별도 미수행 |
| 다른 네트워크 외부 확인(가이드 연습 권장) | 사용자 PC(EC2 외부) 브라우저/curl 성공; 별도 물리 네트워크는 미확인 | 추가 시연 권장, 원래 명세 A/B는 충족 |
| 가이드의 README 내용 | 방식, 주소, 스크린샷, 구성값, SG, IAM, 정리 후 주소 사라짐 안내와 링크를 보강 | 완료 |
| 키 파일 커밋 방지 | ZIP에 키 없고 .gitignore 추가 | 완료; ZIP 내부 검사 완료 시 프라이버시 확인 |
| 정리 완료 후 Billing 재확인 | 삭제 보류 상태. 구축 당시 Billing은 0.00 미수금, 99.67 크레딧 | 향후 필수/권장 시점 구분 |
| 보너스 HTTPS, Docker | 사용자의 요청대로 제외 | 필수 아님 |

## 4. 평가표 대응

| 평가 영역 | 준비 자료 / 위치 |
|---|---|
| 기능 시연 | [evaluation-demo.md](evaluation-demo.md) 2~7절 |
| 네트워크·보안 구성 원리 | [evaluation-demo.md](evaluation-demo.md) 2~4절 및 [evaluation-qa.md](evaluation-qa.md) 1~2절 |
| 검증 방식/리소스 추적 | 시연 5~7절, Q18/Q27 |
| 라우팅 기본 경로와 IAM/SG 책임 구분 | Q3~Q14 |
| SSH 제한·문제 해결·로그 | Q15, Q20~Q23 및 트러블슈팅 |
| 확장 설계 및 예상치 못한 비용 대응 | Q24~Q27 |
| 종료/삭제 증빙 | 체크리스트에 실제 완료 후 표시하는 항목별 근거 추가 |

## 5. 현재 남은 두 가지

1. **서울 리전 예외**를 평가자에게 투명하게 알린다. 서울에 만들어졌다고 주장하지 않는다.
2. 서비스 시연 종료 후 체크리스트의 신규 c31 리소스만 실제 삭제·종료하고 EC2/EBS/EIP/IGW/VPC 각각 증거를 남긴다. 필요하면 다음 날 Billing도 확인한다. 사용자가 유지 요청한 상태이므로 지금 임의로 삭제하지 않는다.

현재 ZIP은 **평가 준비 및 실행 시연용 제출 패키지**다. 파일 구성과 기능 증빙은 충실하지만 정리 완료 증빙이 생기기 전까지 전체 명세를 100% 완료했다고 보지 않는다.

## 추가 실습 검증 (2026-12-10 21:57 KST)

제한된 STS 역할로 실제 VPC·서브넷·IGW·Route Table·SG·EC2·EBS 재조회 성공. IAM 정책 모의평가에서 EC2 VPC 조회/생성 허용, S3 목록·RDS 생성·IAM 사용자 생성은 implicitDeny. EIP/NAT 0, 월간 예산 $0.01 확인. [실행 결과](evaluation-practice-evidence.txt)와 [6개 실습 가이드](evaluation-practice.md)를 추가했다. 실제 리소스는 변경하지 않았다.
