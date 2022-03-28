### MainController
### 메인화면
#### /main/home
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board | string | true |  | 게시글 고유 번호 |

#### Request HTTP Example:
```css
GET /user/join HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
   "i_board" : "1"
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board_list | Number | true | | 게시판 종류 |
| board_list_nm | string | true | | board_list table join |
| board_title | string | true | | 게시글 제목 |
| i_user | Number | true | | 사용자 고유 번호 |
| m_dt | Date | true | current_timestamp() | 수정 시간 |
| favoriteBoard | Number | true |  | favorite_board table join for count |

#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
   "i_board_list" : 2,
   "board_list_nm" : "공지사항",
   "board_title" : "긴급점검 공지",
   "i_user" : "1"
   "m_dt" : "2022-02-16 16:49:06"
   "favoriteBoard" : "35"
}
```
<br></br>
### 게시판
#### /main/menu/notice and /main/menu/community etc..
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board | string | true |  | 게시글 고유 번호 |

#### Request HTTP Example:
```css
GET /user/join HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
   "i_board" : "1"
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board_list | Number | true | | 게시판 종류 |
| board_list_nm | string | true | | 게시판 이름 |
| board_title | string | true | | 게시글 제목 |
| i_user | Number | true | | 사용자 고유 번호 |
| user_nm | string | true | | user table join |
| m_dt | Date | true | current_timestamp() | 수정 시간 |
| count(i_favorite_board) | Number | true |  | 게시글 좋아요 수 |
| board_hit | Number | true | | 조회수 |

#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
   "i_board_list" : 2,
   "board_list_nm" : "공지사항",
   "board_title" : "긴급점검 공지",
   "i_user" : "1"
   "user_nm" : "어드민"
   "m_dt" : "2022-02-16 16:49:06"
   "favoriteBoard" : "35"
   "board_hit" : "216"
}
```
<br></br>
### 게시글 작성화면
#### /main/menu/newpost
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board_list | Number | true |  | 게시판 고유 번호 |

#### Request HTTP Example:
```css
GET /user/join HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
   "i_board_list" : "2"

}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| board_list_nm | string | true | | 게시판 이름 |

#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
   "board_list_nm" : "공지사항",
}
```
<br></br>
### 게시글 작성
#### /main/menu
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board_list | Number | true |  | 게시판 고유 번호 |
| board_title | string | true |  | 게시글 제목 |
| board_ctnt | string | true |  | 게시글 내용 |
| i_user | Number | true |  | 사용자 고유 번호 |

#### Request HTTP Example:
```css
POST/user/join HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
   "i_board_list" : "2"
   "board_title" : "긴급점검 공지"
   "board_ctnt" : "서버 문제로 인해 긴급점검 예정입니다."
   "i_user" : "1"

}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| stateCode | Number | true | | 상태 코드 |
| stateMessage | string | true | | 상태 메세지 |
| resultCode | string | true | | 결과 코드 |
| message | string | true | | 결과 메세지 |
#### Response HTTP Example:
```css
HTTP/1.1 201 Created
Content-Type: application/json;charset-UTF-8
{
   "stateCode" : 201,
   "stateMessage" : "Created",
   "resultCode" : "result",
   "message" : "등록완료"
}
```
<br></br>
### 게시글 수정화면
#### /main/menu
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board | Number | true |  | 게시글 고유 번호 |

#### Request HTTP Example:
```css
GET /user/join HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
   "i_board" : "1"
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board| Number | true |  | 게시글 고유 번호 |
| i_board_list | Number | true |  | 게시판 고유 번호 |
| board_list_nm | Number | true |  | 게시판 이름 |
| board_title | string | true |  | 게시글 제목 |
| board_ctnt | string | true |  | 게시글 내용 |

#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
   "i_board" : "1"
   "i_board_list" : "2"
   "board_list_nm" : "공지사항"
   "board_title" : "긴급점검 공지"
   "board_ctnt" : "서버 문제로 인해 긴금점검 예정입니다."
}
```
<br></br>
### 게시글 수정
#### /main/menu
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board_list | Number | true |  | 게시판 종류 |
| board_title | string | true |  | 게시글 제목 |
| board_ctnt | string | true |  | 게시글 내용 |
| i_user | Number | true |  | 사용자 고유 번호 |

#### Request HTTP Example:
```css
PUT/user/join HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
  "i_board_list" : "2"
   "board_title" : "긴급점검 공지"
   "board_ctnt" : "서버 문제 긴급점검 완료했습니다."
   "i_user" : "1"
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| stateCode | Number | true | | 상태 코드 |
| stateMessage | string | true | | 상태 메세지 |
| resultCode | string | true | | 결과 코드 |
| message | string | true | | 결과 메세지 |


#### Response HTTP Example:
```css
HTTP/1.1 201 Created
Content-Type: application/json;charset-UTF-8
{
   "stateCode" : 200,
   "stateMessage" : "OK",
   "resultCode" : "result",
   "message" : "게시글이 수정되었습니다."
}
```
<br></br>
### 게시글 수정삭제
#### /main/menu
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board | Number | true |  | 게시글 고유 번호 |
| i_user | Number | true |  | 사용자 고유 번호 |

#### Request HTTP Example:
```css
DELETE /user/join HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
   "i_board" : "1"
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| stateCode | Number | true | | 상태 코드 |
| stateMessage | string | true | | 상태 메세지 |
| message | string | true | | 결과 메세지 |

#### Response HTTP Example:
```css
HTTP/1.1 204 No Content
Content-Type: application/json;charset-UTF-8
{
   "stateCode" : 204,
   "stateMessage" : "No Content",
   "message" : "게시글이 삭제되었습니다."
}