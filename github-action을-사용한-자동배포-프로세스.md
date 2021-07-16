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

## github에 key등록

github에서 aws에 접근하기 위해 key를 등록해줍니다.

레포지토리로 가서

1. Setting으로 들어간다음

2. Secrets탭으로 갑니다.

3. New repository secret버튼을 눌러 IAM에서 생성한 사용자의 Access Key ID, Secret_Access_key, Region을 저장해줍니다. 

![image](https://user-images.githubusercontent.com/34911173/125959746-9795ca3b-7ca6-4b51-8558-d9d52acbd735.png)

## EC2 awscli에 등록

EC2에 awscli를 설치 후 사용자 등록을 합니다.

```bash
# 설치
$ sudo apt update
$ sudo apt install awscli

# 사용자 설정
$ aws configure

AWS Access Key ID [None]: Access_key_ID 입력
AWS Secret Access Key [None]:  Secret_Access_Key 입력
Default region name [None]: ap-northeast-2
Default output format [None]: 그냥 Enter 입력
```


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

github 레포지토리에 가서 github action을 작성해줍니다.

CI WorkFlow중에서 node.js를 선택한다.

![image](https://user-images.githubusercontent.com/34911173/125960781-ba7e2643-8073-494c-bc1d-c2b208848d68.png)

yml파일을 작성한다.

```yaml
name: ServerDeploy
on:
  push:
    branches:
      - server  # 타겟 브랜치를 설정한다.
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      # 브랜치에 checkout해 코드를 가져온다
      - name: Checkout source code.
        uses: actions/checkout@v2
      # node 버전을 확인한다.
      - name: Check Node v
        run: node -v
      # 직업폴더를 설정 한 수 의존 파일을 설치한다.
      - name: Install Dependencies
        working-directory: ./server
        run: yarn install --frozen-lockfile
      # Build한다
      - name: Build # Fastify Build and Start
        working-directory: ./server
        run: yarn build
      # S3에 올리기 전에 zip으로 압축한다.
      - name: zip create
        working-directory: ./server/dist
        run: zip -qq -r ./server.zip .
        shell: bash
     # AWS 사용자 정보를 입력한다.
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}
      # S3에 올린다.
      - name: Upload to S3 # Upload build file to S3
        working-directory: ./server
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
      # aws s3 cp --region ap-northeast-2 **./server.zip** s3://**S3버킷이름/S3에서-업로드하고자-하는-폴더**/**server.zip** 원하는 이름대로 수정한다.
        run: |
          aws s3 cp --region ap-northeast-2 ./server.zip s3://mapclone-server/server/server.zip
      - name: Deploy # Deploy to EC2
        working-directory: ./server
        run: aws deploy create-deployment
          --application-name **Code Deploy 어플리케이션 이름**
          --deployment-config-name CodeDeployDefault.AllAtOnce
          --deployment-group-name **Code Deploy 그룹 이름**
          --s3-location bucket=**S3버킷이름**,key=**S3폴더이름/파일이름.zip**,bundleType=zip
```

위의 작업으로 S3까지 업로드 할 수 있다.

# appspec 작성

## appspec.yml

배포해야할 root경로에 appspec.yml파일을 생성한다.

이름이 꼭 appspec.yml이여야 한다.

```yaml
version: 0.0
os: linux
files:
  - source: /
    destination: /home/ubuntu/server
    overwrite: yes
permissions:
  - object: /home/ubuntu/server
    owner: ubuntu
    group: ubuntu
    mode: 755
hooks:
  BeforeInstall:
    - location: scripts/before_install.sh
      timeout: 300
      runas: ubuntu
  AfterInstall:
    - location: scripts/after_install.sh
      timeout: 300
      runas: ubuntu
  ApplicationStart:
    - location: scripts/application_start.sh
      timeout: 300
      runas: ubuntu

```

## before_install.sh

Code deploy가 돌아가는 환경에서 node는 설치된 상태지만 npm이 없다.

이에 npm을 따로 설치해줘야 한다.

```shell
#!/bin/bash

# Install node.js
curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
sudo apt install -y nodejs
sudo apt-get install npm -y
node -v
npm -v
```

## after_install.sh

의존파일을 설치해준다.

```shell
#!/bin/bash
cd /home/ubuntu/server
sudo rm -rf ./node_modules
sudo npm install
```

## application_start

서버를 실행한다.

```shell
#!/bin/bash

cd /home/ubuntu/server

npm run start
```