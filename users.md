## 사용자 생성 API

### Post

#### 성공 시 리턴
```javascript
{
  "success": true/false
  "userId": 0    // USER_TB.ID
}
```

#### Validation
1. 이메일은 중복 생성할 수 없다.