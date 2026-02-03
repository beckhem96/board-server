# UserController API 테스트 가이드

## 기본 설정

- **Base URL**: `http://localhost:8080`
- **Content-Type**: `application/json`

---

## 1. 회원가입
```
POST /users/sign-up
```

**Request Body:**
```json
{
    "userId": "testuser",
    "password": "password123",
    "nickName": "테스트유저",
    "isAdmin": false,
    "createTime": "2024-01-01T00:00:00",
    "isWithDraw": false,
    "status": "DEFAULT"
}
```

**Response:**
- 성공: `201 Created` (Body 없음)
- 실패: `500 Internal Server Error` - "회원가입 정보를 확인해주세요."

---

## 2. 로그인
```
POST /users/sign-in
```

**Request Body:**
```json
{
    "userId": "testuser",
    "password": "password123"
}
```

**Response:**
- 성공: `200 OK`
- 실패: `404 NOT_FOUND` (유저 정보 없음)

> **중요**: 로그인 성공 시 세션 쿠키가 설정됩니다. Postman에서 자동으로 쿠키를 관리하므로 이후 API 호출 시 인증이 유지됩니다.

---

## 3. 내 정보 조회
```
GET /users/my-info
```

**Headers:**
- 로그인 세션 쿠키 필요

**Response:**
```json
{
    "userId": "testuser",
    "nickName": "테스트유저",
    "status": "DEFAULT",
    "isAdmin": false
}
```

---

## 4. 로그아웃
```
PUT /users/logout
```

**Headers:**
- 로그인 세션 쿠키 필요

**Response:**
- 성공: `200 OK` (Body 없음)

---

## 5. 비밀번호 변경
```
PATCH /users/password
```

**Headers:**
- 로그인 세션 쿠키 필요 (`@LoginCheck` 적용)

**Request Body:**
```json
{
    "beforePassword": "password123",
    "afterPassword": "newpassword456"
}
```

**Response:**
- 성공: `200 OK`
- 실패: `400 BAD_REQUEST` (비밀번호 불일치)

---

## 6. 회원 탈퇴
```
DELETE /users
```

**Headers:**
- 로그인 세션 쿠키 필요

**Request Body:**
```json
{
    "password": "password123"
}
```

**Response:**
- 성공: `200 OK`
```json
{
    "result": "SUCCESS",
    "userInfo": {
        "userId": "testuser",
        "nickName": "테스트유저"
    }
}
```
- 실패: `400 BAD_REQUEST` (비밀번호 불일치)

---

## 테스트 순서 (권장)

1. **회원가입** (`POST /users/sign-up`)
2. **로그인** (`POST /users/sign-in`) - 세션 쿠키 획득
3. **내 정보 조회** (`GET /users/my-info`)
4. **비밀번호 변경** (`PATCH /users/password`)
5. **로그아웃** (`PUT /users/logout`)
6. **재로그인** (새 비밀번호로)
7. **회원 탈퇴** (`DELETE /users`)

---

## Postman 설정 팁

1. **Collection 생성**: "Board Server - User API"로 생성

2. **Environment 변수 설정**:
   ```
   baseUrl: http://localhost:8080
   userId: testuser
   password: password123
   ```

3. **Headers 설정** (Collection 레벨):
   ```
   Content-Type: application/json
   ```

4. **쿠키 관리**:
   - Postman은 자동으로 세션 쿠키를 관리합니다
   - 로그인 후 동일 도메인의 다른 API 호출 시 쿠키가 자동 전송됩니다

5. **테스트 스크립트 예시** (로그인 후):
   ```javascript
   pm.test("Status code is 200", function () {
       pm.response.to.have.status(200);
   });
   ```
