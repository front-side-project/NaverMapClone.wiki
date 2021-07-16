# 작성중...
# 기본 프로세스
![스크린샷 2021-07-16 오후 1 13 14](https://user-images.githubusercontent.com/34911173/125890697-d6af3210-432c-4893-bcc0-301cc87bde74.png)

# 목차
### 1. [EC2세팅하기](#EC2세팅하기)

### 2. [S3생성](#S3생성)

### 3. [IAM설정](#IAM설정)

### 4. [CodeDeploy 어플리케이션 생성](#CodeDeploy-어플리케이션-생성)

### 5. [github action yml파일 작성](#github-action-yml파일-작성)

### 6. [appspec.yml작성](#appspec-작성)

# EC2세팅하기
EC2에 CodeDeploy에이전트를 설치해야 합니다.

(https://docs.aws.amazon.com/ko_kr/codedeploy/latest/userguide/codedeploy-agent-operations-install-ubuntu.html)

EC2의 ubuntu 버전이 16.04이상이기떄문에 아래의 방법대로 진행합니다.

```bash
sudo apt update
```
```bash
sudo apt install ruby-full

```
```bash
sudo apt install wget
```
다음으로는 홈으로 이동해 CodeDeploy리소스 키트 파일을 다운받습니다.
```bash
cd /home/ubuntu
```
```bash
wget https://**bucket-name**.s3.**region-identifier**.amazonaws.com/latest/install
```
버킷 이름은 우리의 region이 서울(ap-northeast-2)이기 떄문에 

aws-codedeploy-ap-northeast-2

를 입력해주면 됩니다.

```bash
wget https://aws-codedeploy-ap-northeast-2.s3.ap-northeast-2.amazonaws.com/latest/install
```

다운로드 받아진 install파일의 권한을 수정해줍니다.

```bash
chmod +x ./install
```

Ubuntu 20.04 버전의 CodeDeploy 에이전트를 설치하려면 다음을 수행합니다.

```bash
sudo ./install auto > /tmp/logfile
```

설치가 완료된것을 확인하려면 다음 명령어를 실행합니다.

```bash
sudo service codedeploy-agent status
```

# S3생성
S3는 서울region으로 EC2와 맞춰서 생성해줬습니다.

따로 설정한 부분은 없습니다.

# IAM설정

# CodeDeploy 어플리케이션 생성

# github action yml파일 작성
# appspec 작성