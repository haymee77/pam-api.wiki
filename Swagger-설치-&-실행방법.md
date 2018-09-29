### Swagger - npm
https://www.npmjs.com/package/swagger

### Swagger/Swagger-tools 설치
```
$ npm install -g swagger
$ npm install swagger-tools --save
```

### pam-api 설정내용

- 3005번 포트 사용

### pam-api 실행(테스트)
```
$ swagger project start
```

### 배포환경에서 pam-api 실행  
- ubuntu system 에 api.service 로 등록해둠
- 현재 개발DB를 바라보고 있음
- API Document URL: http://13.125.246.193:3005/docs/
```
$ sudo systemctl start api
```

### Swagger Editor
```
$ swagger project edit
$ swagger project edit -s    # linux 에서 브라우저 오픈 없이 실행할 때
```
