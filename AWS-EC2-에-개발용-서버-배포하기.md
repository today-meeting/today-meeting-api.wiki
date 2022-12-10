## 1. github 계정에 ssh 키 등록

하나의 로컬에 여러 계정을 사용하다보니 인증과정에서 충돌이 발생한다. ssh 키를 다른 이름으로 등록 후, ssh 주소를 remote 를 등록하자

`https://github.com/today-meeting/today-meeting-api.git`

## 2. aws ec2 환경설정

1. [git 설치](https://gamoo12.tistory.com/205)
2. [node 설치](https://docs.aws.amazon.com/ko_kr/sdk-for-javascript/v2/developer-guide/setting-up-node-on-ec2-instance.html)
  - 현재 버전에서는 node 18 을 지원하지 않으므로 16으로 설치 (https://stackoverflow.com/questions/72022527/glibc-2-27-not-found-while-installing-node-on-amazon-ec2-instance)

## 3. sftp 연결

- https://medium.com/tensult/configure-ftp-on-aws-ec2-85b5b56b9c94
- `sudo sftp -i today-meeting.pem ec2-user@35.78.83.135`
- `put -r /Users/cattus.2053/workspace/today-meeting/today-meeting/dist today-meeting-api/`
