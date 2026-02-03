# PostController API 테스트 가이드

모든 API는 `@LoginCheck`가 적용되어 있어 로그인 세션이 필요합니다.

## 기본 설정

- **Base URL**: `http://localhost:8080`
- **Content-Type**: `application/json`
- **인증**: 로그인 후 세션 쿠키 필요

---

## 1. 게시글 API

### 1.1 게시글 등록
```
POST /posts
```

**Request Body:**
```json
{
    "name": "게시글 제목",
    "contents": "게시글 내용입니다.",
    "categoryId": 1,
    "userId": 1,
    "fileId": 0
}
```

**Response:**
```json
{
    "status": "OK",
    "code": "SUCCESS",
    "message": "registerPost",
    "data": {
        "name": "게시글 제목",
        "contents": "게시글 내용입니다.",
        "categoryId": 1,
        "userId": 1,
        "fileId": 0
    }
}
```

---

### 1.2 내 게시글 조회
```
GET /posts/my-posts
```

**Response:**
```json
{
    "status": "OK",
    "code": "SUCCESS",
    "message": "myPostInfo",
    "data": [
        {
            "id": 1,
            "name": "게시글 제목",
            "contents": "게시글 내용입니다.",
            "views": 0,
            "categoryId": 1,
            "userId": 1,
            "fileId": 0,
            "createTime": "2024-01-01T00:00:00",
            "updateTime": null
        }
    ]
}
```

---

### 1.3 게시글 수정
```
PATCH /posts/{postId}
```

**Example:** `PATCH /posts/1`

**Request Body:**
```json
{
    "name": "수정된 게시글 제목",
    "contents": "수정된 게시글 내용입니다.",
    "views": 10,
    "categoryId": 1,
    "userId": 1,
    "fileId": 0
}
```

**Response:**
```json
{
    "status": "OK",
    "code": "SUCCESS",
    "message": "updatePosts",
    "data": {
        "id": 1,
        "name": "수정된 게시글 제목",
        "contents": "수정된 게시글 내용입니다.",
        "views": 10,
        "categoryId": 1,
        "userId": 1,
        "fileId": 0,
        "updateTime": "2024-01-02T00:00:00"
    }
}
```

---

### 1.4 게시글 삭제
```
DELETE /posts/{postId}
```

**Example:** `DELETE /posts/1`

**Request Body:**
```json
{
    "id": 1,
    "accountId": 1
}
```

**Response:**
```json
{
    "status": "OK",
    "code": "SUCCESS",
    "message": "deleteposts",
    "data": {
        "id": 1,
        "accountId": 1
    }
}
```

---

## 2. 댓글 API

### 2.1 댓글 등록
```
POST /posts/comments
```

**Request Body:**
```json
{
    "postId": 1,
    "contents": "댓글 내용입니다.",
    "subCommentId": 0
}
```

**Response:**
```json
{
    "status": "OK",
    "code": "SUCCESS",
    "message": "registerComment",
    "data": {
        "postId": 1,
        "contents": "댓글 내용입니다.",
        "subCommentId": 0
    }
}
```

---

### 2.2 댓글 수정
```
PATCH /posts/comments/{commentId}
```

**Example:** `PATCH /posts/comments/1`

**Request Body:**
```json
{
    "id": 1,
    "postId": 1,
    "contents": "수정된 댓글 내용입니다.",
    "subCommentId": 0
}
```

**Response:**
```json
{
    "status": "OK",
    "code": "SUCCESS",
    "message": "updateComment",
    "data": {
        "id": 1,
        "postId": 1,
        "contents": "수정된 댓글 내용입니다.",
        "subCommentId": 0
    }
}
```

---

### 2.3 댓글 삭제
```
DELETE /posts/comments/{commentId}
```

**Example:** `DELETE /posts/comments/1`

**Response:**
```json
{
    "status": "OK",
    "code": "SUCCESS",
    "message": "deleteComment",
    "data": null
}
```

---

## 3. 태그 API

### 3.1 태그 등록
```
POST /posts/tags
```

**Request Body:**
```json
{
    "name": "Spring",
    "url": "/tags/spring",
    "postId": 1
}
```

**Response:**
```json
{
    "status": "OK",
    "code": "SUCCESS",
    "message": "registerTag",
    "data": {
        "name": "Spring",
        "url": "/tags/spring",
        "postId": 1
    }
}
```

---

### 3.2 태그 수정
```
PATCH /posts/tags/{tagId}
```

**Example:** `PATCH /posts/tags/1`

**Request Body:**
```json
{
    "id": 1,
    "name": "SpringBoot",
    "url": "/tags/springboot",
    "postId": 1
}
```

**Response:**
```json
{
    "status": "OK",
    "code": "SUCCESS",
    "message": "updateTag",
    "data": {
        "id": 1,
        "name": "SpringBoot",
        "url": "/tags/springboot",
        "postId": 1
    }
}
```

---

### 3.3 태그 삭제
```
DELETE /posts/tags/{tagId}
```

**Example:** `DELETE /posts/tags/1`

**Request Body:**
```json
{
    "id": 1,
    "name": "SpringBoot",
    "url": "/tags/springboot",
    "postId": 1
}
```

**Response:**
```json
{
    "status": "OK",
    "code": "SUCCESS",
    "message": "deleteTag",
    "data": {
        "id": 1,
        "name": "SpringBoot",
        "url": "/tags/springboot",
        "postId": 1
    }
}
```

---

## Postman 설정 팁

1. **Collection 생성**: "Board Server - Post API"로 생성
2. **Environment 변수 설정**:
   - `baseUrl`: `http://localhost:8080`
   - `postId`: 동적으로 변경
   - `commentId`: 동적으로 변경
   - `tagId`: 동적으로 변경

3. **로그인 처리**:
   - 먼저 로그인 API 호출
   - Postman이 자동으로 세션 쿠키 관리

4. **Headers 설정**:
   ```
   Content-Type: application/json
   ```
