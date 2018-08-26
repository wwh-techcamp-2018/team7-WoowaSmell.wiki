# travis 연동을 통해 배포 자동화에 대한 기술서입니다.

### Travis active
http://travis-ci.org/ 에서 로그인 한 후 해당하는 Repository를 Active 한다.

### .travis.yml 파일 생성
프로젝트 내부에 .travis.yml 파일을 생성한다.
```
language: java
jdk:
  - oraclejdk8

branches:
  only:
    - master
    - dev

# Travis CI 서버의 Home
cache:
  directories:
    - '$HOME/.m2/repository'
    - '$HOME/.gradle'

before_install: cd bazzangee
script:
    - "./gradlew build"

before_deploy:
  - zip -r baezzangee *
  - mkdir -p deploy
  - mv baezzangee.zip deploy/baezzangee.zip

# CI 실행 완료시 메일로 알람
notifications:
    slack: [슬랙주소]

deploy:
  - provider: s3
    access_key_id: $AWS_ACCESS_KEY # Travis repo settings에 설정된 값
    secret_access_key: $AWS_SECRET_KEY # Travis repo settings에 설정된 값
    bucket: baezzangee # 6-3-3에서 생성한 S3 버킷
    region: ap-northeast-2
    skip_cleanup: true
    acl: public_read
    local_dir: deploy # before_deploy에서 생성한 디렉토리
    wait-until-deployed: true
    on:
      repo: wwh-techcamp-2018/team7-WoowaSmell #Github 주소
      branch: master

  - provider: codedeploy
    access_key_id: $AWS_ACCESS_KEY # Travis repo settings에 설정된 값
    secret_access_key: $AWS_SECRET_KEY # Travis repo settings에 설정된 값
    bucket: baezzangee # S3 버킷
    key: baezzangee.zip # 빌드 파일을 압축해서 전달
    bundle_type: zip
    application: BaezzangeeLife-Service # 웹 콘솔에서 등록한 CodeDeploy 어플리케이션
    deployment_group: BaezzangeeLife-Service-group # 웹 콘솔에서 등록한 CodeDeploy 배포 그룹
    region: ap-northeast-2
    wait-until-deployed: true
    on:
      repo: wwh-techcamp-2018/team7-WoowaSmell
      branch: master
```
### AWS Code Deploy 연동
AWS IAM에서 사용자를 추가한다.
* 정책 추가
```
- AmazonS3FullAccess
- AWSCodeDeployFullAccess
```

### IAM Role 추가
AWS IAM에서 Role을 생성한다.
```
- EC2 - AmazonEC2RoleforAWSCodeDeploy
- CodeDeploy - AWSCodeDeployRole
```

### EC2에 Code Deploy Role 추가
- EC2 인스턴스 설정 - IAM 역할 연결/바꾸기 - EC2CodeDeployRole 선택
- 그런데 문제가 있다. 만약 S3와 EC2를 연결했다면, EC2의 IAM역할에 이미 S3 AmazonS3FullAccess에 대한 역할이 있을 것이다. 아직 연결을 안했다면 겹칠 것이다. 
- 그래서 하나의 IAM에 AmazonEC2RoleforAWSCodeDeploy과 AmazonS3FullAccess를 정책연결에 같이 추가하고 IAM 역할을 지정하면 된다.

### EC2에 CodeDeploy Agent 설치
```
sudo yum -y update
sudo yum install -y aws-cli

sudo aws configure
Access Key - [ 입력 ]
Secret Access Key - [ 입력 ]
region name - [ap-northeast-2]
output format - [json]

aws s3 cp s3://aws-codedeploy-ap-northeast-2/latest/install . --region ap-northeast-2
chmod +x ./install
sudo ./install auto
 - 혹시 ruby 관련 error가 뜬다면 pip install ruby를 실행하여 설치해준다.

sudo service codedeploy-agent status
 - agent 실행 상태를 확인할 수 있다.

sudo vim /etc/init.d/codedeploy-startup.sh
 - 아래 스크립트를 추가하여 부팅시 agent가 실행될 수 있도록 한다.
#!/bin/bash

echo 'Starting codedeploy-agent'
sudo service codedeploy-agent start
```
### travis 환경변수 설정
http://travis-ci.org/에 들어가서 해당 repository의 setting에 들어가서 환경변수를 추가할 수 있다.
- AWS_ACCESS_KEY, AWS_SECRET_KEY

### AWS CodeDeploy 애플리케이션 생성
애플리케이션 생성
```
- 배포 유형: 현재 위치 배포
- 환경 구성: Amazon EC2 인스턴스 Name-Value 선택
- 배포 구성: CodeDeployDefault.OneAtATime 선택
- 서비스 역할 ARN: CodeDeployRole 선택
```
### AWS CodeDeploy의 설정(appspec.yml)
프로젝트 내부에 appspec.yml를 생성한다.
```
version: 0.0
os: linux
files:
  - source: /
    destination: /home/ubuntu/Project/travis/build

hooks:
  AfterInstall:
    - location: execute-deploy.sh
      timeout: 180
```
### CodeDeploy 스크립트 생성
EC2에 CodeDeploy 파일을 생성한다.
```
vi /home/ec2-user/app/travis/deploy.sh

#!/bin/bash

REPOSITORY=/home/ec2-user/app/travis

echo "> 현재 구동중인 애플리케이션 pid 확인"

CURRENT_PID=$(pgrep -f bazzangee)

echo "$CURRENT_PID"

if [ -z $CURRENT_PID ]; then
    echo "> 현재 구동중인 애플리케이션이 없으므로 종료하지 않습니다."
else
    echo "> kill -15 $CURRENT_PID"
    kill -15 $CURRENT_PID
    sleep 5
fi

echo "> 새 어플리케이션 배포"

echo "> Build 파일 복사"

cp $REPOSITORY/build/build/libs/*.jar $REPOSITORY/jar/

JAR_NAME=$(ls $REPOSITORY/jar/ |grep 'bazzangee' | tail -n 1)

echo "> JAR Name: $JAR_NAME"

nohup java -jar -Dspring.profiles.active=dev $REPOSITORY/jar/$JAR_NAME &\
```
-Dspring.profiles.active를 통하여 어떤 spring.profile로 실행할지 설정할 수 있다.

### execute-deploy.sh 생성
프로젝트 내부에 배포 스크립트를 실행하는 execute-deploy.sh를 생성한다.
```
#!/bin/bash
/home/ec2-user/app/travis/deploy.sh > /dev/null 2> /dev/null < /dev/null &
```

##### 참고사이트 - http://jojoldu.tistory.com/265