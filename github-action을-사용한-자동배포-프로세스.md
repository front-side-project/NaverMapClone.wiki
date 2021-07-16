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

## EC2 IAM설정

먼저 IAM콘솔로 갑니다. 

1.역할에 들어가서

2.역할만들기 버튼을 누릅니다.

![스크린샷 2021-07-16 오후 5 39 43](https://user-images.githubusercontent.com/34911173/125919686-3dade3b8-dae8-49b9-9f38-71efeed1cd99.png)

다음으로

1. EC2를 선택한 후

2. 다음을 누릅니다.

![스크린샷 2021-07-16 오후 5 47 28](https://user-images.githubusercontent.com/34911173/125920433-037250ed-3351-411d-995d-4216c28e02aa.png)

권한 정책중 아래 두가지를 검색해서 체크한 후 다음으로 넘어갑니다.

1) AWSCodeDeployFullAccess

2) AmazonS3FullAccess

[AmazonS3FullAccess 검색 예시]
![스크린샷 2021-07-16 오후 5 51 12](https://user-images.githubusercontent.com/34911173/125920919-a29ef9e7-9d22-4694-86d0-4526d08e2ca1.png)

**태그**는 아무런 작업을 하지않고 넘어갔습니다.

**검토**에서 적절한 이름을 설정해주고 역할을 만들어 줍니다.

EC2로 가서 만들어준 IAM을 설정해 줍니다.

해당 인스턴스에 가서 우클릭 후 

1. 보안탭으로 간 후

2. IAM역할 수정으로 들어갑니다.

![스크린샷 2021-07-16 오후 5 55 18](https://user-images.githubusercontent.com/34911173/125921656-3ee1805c-ad33-4831-b5b8-3f40b2c1cee2.png)

이후에 만들어둔 IAM역할을 추가한 후 저장합니다.

![스크린샷 2021-07-16 오후 5 58 10](https://user-images.githubusercontent.com/34911173/125922150-d6596315-84bc-48d1-bfe7-0b1e4a93f5f9.png)

## CodeDeploy IAM설정

IAM콘솔로 갑니다. 

1.역할에 들어가서

2.역할만들기 버튼을 누릅니다.

![스크린샷 2021-07-16 오후 5 39 43](https://user-images.githubusercontent.com/34911173/125919686-3dade3b8-dae8-49b9-9f38-71efeed1cd99.png)

다음으로

1. CodeDeploy를 선택한 후

2. 하단에 있는 사용사례 중 CodeDeploy선택 후

3. 다음 버튼을 누릅니다.

![image](https://user-images.githubusercontent.com/34911173/125956052-ee4105c8-1378-42ce-8dc2-62c09bbae754.png)

**역할, 태그**는 따로 설정할 것이 없고 적절한 역할 이름을 만들어줍니다. 

## github action 사용자 추가

IAM콘솔로 갑니다. 

1.사용자에 들어가서

2.사용자 추가 버튼을 누릅니다.

![image](https://user-images.githubusercontent.com/34911173/125958482-b6ab7c9d-8dd3-4039-acb2-eb1221644c7b.png)

사용자 추가에서

1. 이름을 지어주고

2. 프로그래밍 방식 엑세스를 체크해줍니다.

![image](https://user-images.githubusercontent.com/34911173/125958693-1c45605c-de55-4908-84fd-06765c0ef1a9.png)

다음으로

1. 기존 정책에 직접 연결을 선택하고

2. 권한 정책중 아래 두가지를 검색해서 체크한 후 다음으로 넘어갑니다.

1) AWSCodeDeployFullAccess

2) AmazonS3FullAccess

![image](https://user-images.githubusercontent.com/34911173/125958883-ab877a84-f22e-455b-8610-21fef8b4ebd3.png)

**태그**는 넘어가고 사용자를 생성합니다.

> 결과로 나온 엑세스 키 ID등 정보는 .csv로 꼭 저장합니다.

# CodeDeploy 어플리케이션 생성

CodeDeploy 서울 region 콘솔에 가서

1. 어플리케이션에 들어간 후 

2. 어플리케이션 생성 버튼을 눌러줍니다.

![image](https://user-images.githubusercontent.com/34911173/125957027-0eb86e7c-d4ae-4c99-ba8e-a6a1853255fd.png)

다음으로 

1. 어플리케이션 이름을 적절히 지어준 후

2. 컴퓨팅 플랫폼으로 **EC2/온프레미스**를 선택합니다.

![image](https://user-images.githubusercontent.com/34911173/125957371-30dd031e-792c-4db4-8fb6-53b142e35c84.png)

다음으로

1. 배포 그룹 생성을 누릅니다.

![image](https://user-images.githubusercontent.com/34911173/125957698-29cf6cef-881e-499f-ab35-ca40923ccc81.png)

배포 그룹 생성에서

1. 배포 그룹 이름을 지어줍니다.

2. 서비스 역할에선 위에서 만든 IAM을 선택해줍니다.

3. 배포 유형은 현재위치를 선택합니다.

4. 환경 구성은 Amazon EC2 인스턴스를 선택하고 키로 Name을 적고 값으로 EC2를 선택합니다.

5. 배포설정은 기본값인 CodeDeployDefault.AllAtOnce를 선택합니다.

6. 마지막으로 로드 밸런서에서 로드 밸런싱 활성화 체크를 풀어준 뒤 배포 그룹을 생성해줍니다.

# github action yml파일 작성
# appspec 작성