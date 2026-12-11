# Codyssey B3-1 — 트러블슈팅 보고서

## 1. 서울 리전 사용 불가

- 증상: AWS 콘솔에 서울 리전 선택기가 표시되지 않음.
- 가설: 간편 가입 프로젝트의 기본 리전 제한.
- 검증: AWS Settings 프로젝트 상세에서 Sydney(ap-southeast-2), AWS 공식 [프로젝트 리전 안내](https://docs.aws.amazon.com/accounts/latest/reference/project-regions.html) 확인.
- 조치: 유료 플랜 전환 없이 사용자의 대체 진행 승인을 받아 Sydney에서 작업.
- 결과: 인프라 배포 성공. 원래 서울 리전 요구와 다름을 제출 문서에 명시.
- 재발 방지: 리소스 생성에 앞서 프로젝트 리전, 계정 플랜, 평가 요구사항을 확인.

## 2. SSH 개인 키 권한 오류

- 증상: 최초 실제 SSH 접속 시 `UNPROTECTED PRIVATE KEY FILE`, `bad permissions`, `Permission denied (publickey)` 발생.
- 가설: Windows 개인 키 파일 ACL에 다른 그룹의 읽기 권한이 포함됨.
- 검증: OpenSSH 오류가 추가 그룹의 권한을 지목했다.
- 조치: 키의 상속 ACL 제거 및 현재 사용자 읽기 권한만 부여. 개인 키를 채팅이나 결과물로 노출하지 않음.
- 결과: SSH 로그인 성공 후 cloud-init 상태 및 설치 로그를 실제 조회했다.
- 재발 방지: 키를 저장한 후 SSH 클라이언트의 보안 요건에 맞춰 읽기 권한을 점검하고 공개 자료에 키를 포함하지 않는다.

## 3. 초기 웹 접속 실패

- 증상: Chrome에서 `ERR_CONNECTION_REFUSED`.
- 가설: EC2는 running이지만 Nginx 설치 및 포트 바인딩이 아직 완료되지 않았음.
- 검증: SSH 접속 후 `cloud-init status`가 running, `systemctl is-active nginx`가 inactive, dnf install 출력이 진행 중임을 확인.
- 조치: `cloud-init status --wait`로 설치 종료까지 기다리고, Nginx 문법과 LISTEN 포트를 검증.
- 결과: cloud-init done, service active, Nginx 문법 검사 성공, 내부와 외부 /health 모두 HTTP 200 OK.
- 재발 방지: EC2 상태 검사와 웹 앱 readiness 검증을 별도 단계로 취급한다. 무조건 SG를 확대하거나 새로운 EC2를 만들지 않는다.

![실제 브라우저 외부 접속 성공](http-success.png)

[실제 AWS 배포 조회 증빙](deployment-evidence.txt)

