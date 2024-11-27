# 리눅스 명령어 및 설정 순서

## 리눅스 시간대 변경 (EC2 인스턴스)

### 현재 시간대 확인
```
timedatectl
```

### 리눅스 시간대 변경 (EC2 인스턴스)
```
sudo timedatectl set-timezone Asia/Seoul
```

***

# PM2 애플리케이션 시간대 설정

## 1. ecosystem.config.js 파일을 프로젝트 루트 디렉토리에 생성

### 파일 생성
```
nano ecosystem.config.js
```
- nano 텍스트 편집기가 열리니까 내용 입력
- 내용
```
module.exports = {
  apps: [
    {
      name: 'main',  
      script: 'dist/main.js',
      instances: 2,
      exec_mode: 'cluster',
      env: {
        TZ: 'Asia/Seoul',
      },
      env_production: {
        TZ: 'Asia/Seoul',
      },
    }
  ]
};
```

### 파일 저장 후 nano 에디터 나가기
- 저장: Ctrl + O
- 저장할 파일 이름 확인: Enter (기본적으로 ecosystem.config.js)
- 종료: Ctrl + X

### 파일 내용 확인
```
cat ecosystem.config.js
```

## 2. PM2 애플리케이션 실행
```
pm2 start ecosystem.config.js
```
- name: 'main'으로 설정한 애플리케이션은 main이라는 이름으로 PM2에 등록됨.

## 3. PM2 로그 확인
```
pm2 logs
```
- 이때 시간대가 KST로 나오면 설정 잘 된 것임.

## 4. 실행된 애플리케이션 확인
```
pm2 list
```
```
┌────┬─────────────┬───────┬──────┬───────────┬──────────┬──────────┐
│ id │ name        │ mode  │ ↺    │ status    │ cpu      │ memory   │
├────┼─────────────┼───────┼──────┼───────────┼──────────┼──────────┤
│ 0  │ main        │ fork  │ 0    │ online    │ 0%       │ 120MB    │
└────┴─────────────┴───────┴──────┴───────────┴──────────┴──────────┘
```

***

# 참고 링크

**▼ MongoDB Atlas timezone 설정 방법** <br>
https://www.mongodb.com/community/forums/t/how-to-change-the-data-timezone-in-mongodb-atlas/169488/3

**▼ Linux timezone 설정 방법** <br>
https://docs.rackspace.com/docs/set-the-date-and-time-timezone-on-a-linux-server

**▼ PM2 Configuration File** <br>
https://pm2.keymetrics.io/docs/usage/application-declaration/