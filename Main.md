### MainController
### 메인화면
#### /main/home
<br></br>
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board | string | true |  |  |

#### Request HTTP Example:
```css
GET /user/join HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
   "I_BOA" : "1"
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| message | string | true | | 결과 메세지 |
| message | string | true | | 결과 메세지 |
#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
   "stateCode" : 200,
   "stateMessage" : "OK",
   "resultCode" : "result",
   "message" : "회원가입이 성공하였습니다."
}
```