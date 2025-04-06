## API 명세서
![스크린샷 2025-04-06 오후 11 05 34](https://github.com/user-attachments/assets/4931178f-702a-49da-92c6-3aa2a1f7a16a)

<h1>회원가입</h1>
<h3><strong>예시 API (<code>/api/v1/auth/signup</code>)</strong></h3>

메서드 | 요청 URL
-- | --
POST | http://{SERVER_URL}/api/v1/auth/signup


<p><a href="https://www.notion.so/1cb2dc3ef514808791eec31105b6e9a4?pvs=21">로그인</a></p>
<p><a href="https://www.notion.so/1cb2dc3ef514802aaeb2d5e61d011790?pvs=21">로그아웃</a></p>
<p><a href="https://www.notion.so/1cb2dc3ef51480e7b083e0bab3817c1b?pvs=21">토큰 재발급</a></p>
<!-- notionvc: 3a90dc58-b1b3-4f9e-80f8-7640640bdba0 --># 회원가입

### **예시 API (`/api/v1/auth/signup`)**

| **메서드** | **요청 URL** |
| --- | --- |
| POST | http://{SERVER_URL}/api/v1/auth/signup |

### **Request Header**

| **파라미터** | **타입** | **필수여부** | **설명** | 특이사항 |
| --- | --- | --- | --- | --- |
| Content-Type | String | 필수 | application/json |  |

### **Request Elements**

| **파라미터** | **타입** | **필수여부** | **설명** |
| --- | --- | --- | --- |
| username | String | O | 사용자 아이디 |
| password | String | O | 사용자 비밀번호 |
| gender | String | O | 사용자 성별 |
| age | Int | O | 사용자 나이 |

### **Response Elements**

| **필드** | **타입** | **설명** |
| --- | --- | --- |
| id | Long | PK |
| username | String | 사용자 아이디 |
| gender | String | 사용자 성별 |
| age | Integer | 사용자 나이 |

[[로그인](https://www.notion.so/1cb2dc3ef514808791eec31105b6e9a4?pvs=21)](https://www.notion.so/1cb2dc3ef514808791eec31105b6e9a4?pvs=21)

[[로그아웃](https://www.notion.so/1cb2dc3ef514802aaeb2d5e61d011790?pvs=21)](https://www.notion.so/1cb2dc3ef514802aaeb2d5e61d011790?pvs=21)

[[토큰 재발급](https://www.notion.so/1cb2dc3ef51480e7b083e0bab3817c1b?pvs=21)](https://www.notion.so/1cb2dc3ef51480e7b083e0bab3817c1b?pvs=21)