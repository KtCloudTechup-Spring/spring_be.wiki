# EC2 Key Pair를 이용한 SSH 접속 가이드

이 문서는 **AWS EC2 인스턴스에 Key Pair(.pem 파일)를 사용하여 SSH로 안전하게 접속하는 방법**을 설명합니다.  
초기 서버 접속, 키 관리, 권한 설정까지 한 번에 정리된 가이드입니다.

---

## 1. Key Pair 생성 및 다운로드 (AWS Console)

EC2 인스턴스에 SSH로 접속하기 위해서는 **Key Pair(키 페어)** 가 필요합니다.  
Key Pair는 **개인키(.pem)** 와 **공개키** 한 쌍으로 구성되며, 개인키는 로컬에 보관하고 공개키는 서버에 등록됩니다.

### 1-1. Key Pair 생성

1. AWS Console 접속
2. **EC2 서비스** → **네트워크 및 보안** → **키 페어(Key Pair)** 이동
3. **키 페어 생성(Create key pair)** 클릭
4. 아래와 같이 설정합니다

| 항목 | 값 |
|----|----|
| 이름 | 사용할_이름 (예: `spring`) |
| 키 페어 형식 | `RSA` |
| 프라이빗 키 파일 형식 | `.pem` |

5. **키 페어 생성** 버튼 클릭

➡️ 생성 즉시 `spring.pem` 파일이 자동으로 다운로드됩니다.  
⚠️ **이 파일은 다시 다운로드할 수 없으므로 반드시 안전하게 보관하세요.**

---

## 2. 로컬에서 공개키(Public Key) 추출

EC2 서버에 등록할 **공개키**를 로컬에서 추출합니다.  
AWS에서 생성한 `.pem` 파일은 **개인키**이며, 이로부터 공개키를 생성할 수 있습니다.

### 2-1. 공개키 추출 명령

```bash
# 로컬 터미널 실행
# 경로와 파일명은 본인의 환경에 맞게 수정
ssh-keygen -y -f ~/dev/key/spring.pem
```
### 2-2. 출력 결과 예시
text
코드 복사
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDc...
➡️ 이 한 줄 전체를 복사해 두세요.
(이 문자열이 EC2 서버에 등록할 공개키입니다)

## 3. EC2 서버에 공개키 등록
이제 EC2 인스턴스에 접속하여 공개키를 authorized_keys 파일에 등록합니다.

💡 이미 접속 가능한 세션이 있거나, AWS에서 기본 제공한 키로 최초 접속한 상태여야 합니다.

### 3-1. 현재 사용자 확인
bash
코드 복사
whoami
출력 결과가 다음 중 하나인지 확인합니다.

Amazon Linux: ec2-user

Ubuntu: ubuntu

이 가이드에서는 ec2-user 기준으로 설명합니다.

### 3-2. .ssh 디렉토리 생성
bash
코드 복사
mkdir -p ~/.ssh
-p 옵션으로 이미 존재해도 에러 없이 넘어갑니다.

SSH 관련 설정과 키 파일은 반드시 .ssh 디렉토리 안에 존재해야 합니다.

### 3-3. authorized_keys 파일에 공개키 등록
bash
코드 복사
nano ~/.ssh/authorized_keys
편집기(nano)가 열리면:

2단계에서 복사한 ssh-rsa ... 문자열을 그대로 붙여넣기

저장: Ctrl + O → Enter

종료: Ctrl + X

## 4. 권한 설정 (⚠️ 매우 중요)
SSH는 보안을 위해 권한이 느슨하면 접속을 거부합니다.
아래 권한 설정은 필수입니다.

### 4-1. .ssh 디렉토리 권한
bash
코드 복사
chmod 700 ~/.ssh
소유자만 읽기/쓰기/실행 가능

### 4-2. authorized_keys 파일 권한
bash
코드 복사
chmod 600 ~/.ssh/authorized_keys
소유자만 읽기/쓰기 가능

## 5. 로컬에서 SSH 접속
모든 설정이 완료되면, 로컬에서 EC2로 SSH 접속을 시도합니다.

### 5-1. SSH 접속 명령
bash
코드 복사
ssh -i ~/dev/key/spring.pem ec2-user@3.34.198.156
형식 설명:

text
코드 복사
ssh -i [개인키 경로] [사용자명]@[EC2 퍼블릭 IP]
예시:

개인키: spring.pem

사용자: ec2-user

퍼블릭 IP: 3.34.198.156