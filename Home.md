# project : Note App
### 2016014293 김지은

***사용 Frameworks**<br>
-Polymer<br>
-Node.js(Express)<br>
-SQLite

***지원 기능**<br>
-노트 상단바 분홍색/하얀색<br>
-저장된 노트 초록색<br>
-노트 글쓰기<br>
-노트 저장하기<br>
-저장된 노트 검색하기(미완성)<br>
-저장된 노트 지우기(미완성)<br>
-노트 저장될때 노트 작성한 날짜와 시간과 함께 저장<br>
-Drawing. 그림그리기<br>
-ToDoList. 오늘 할일 점검페이지<br>
-캘린더 (Date. Calender)<br>
-시간(Time)<br>
-PhotoEditor. 사진편집기(미완성)<br>
<br>
<br>
***노트앱 스크린샷**<br>
![](http://postfiles5.naver.net/MjAxNzA0MjdfNjQg/MDAxNDkzMjY4MjA4NTMx.a8ksoAPDhgrxYzIpMB3eMjrBCH-9BIx8ofNRB7vIr0kg.yMApgf3htfIH9cDnGjJ8R-iHlIzJ5BAkpVWlPUZfqp0g.JPEG.kimjieun211/1.JPG?type=w2)
![](http://postfiles11.naver.net/MjAxNzA0MjdfMTEx/MDAxNDkzMjY4MjA4OTYw.E_3U6K5_IgLuGUWo0BVbDoHfP54hOTZAXq59AXlgY90g.VUyjsFHPE5OKQ_ACXyhMvxQby1VGasVVhZIre0z2UY4g.JPEG.kimjieun211/2.JPG?type=w2)
![](http://postfiles15.naver.net/MjAxNzA0MjdfNCAg/MDAxNDkzMjY4MjA5Mjgw.kZbxWH7cg8e94JOAdFQC9lfeADOoAXLp__6FodAf1WEg.SPr2-mEiZt70lG1SApUjGtRAvfdhutRrN1LRbVb5tXkg.JPEG.kimjieun211/3.JPG?type=w2)
![](http://postfiles7.naver.net/MjAxNzA0MjdfMjU5/MDAxNDkzMjY4MjA5ODE3.0gaanEiSW25pg-75C7uta-9Xz7FleZIRU331GZGBVKgg.kzGWxjzm3D2T4EH9CGY-6c_3pY9mHUErkHtxqSLoi40g.JPEG.kimjieun211/4.JPG?type=w2)
![](http://postfiles4.naver.net/MjAxNzA0MjdfMjQ4/MDAxNDkzMjY4MjEwMzU3.8_fEJwsjmTxdhpFcIblv_9Br47uuaJ8JYEfjsIo-ROEg.D42_U3eKFAljFtkc6dOHR-2vA3fUi5xAfOuLaZbGO44g.JPEG.kimjieun211/5.JPG?type=w2)
![](http://postfiles16.naver.net/MjAxNzA0MjdfMjI4/MDAxNDkzMjY4MjEwNTU2.mDCKTULhXlWC1z8jzX1D6cIbV476kPHSR7b7T4SU0b4g.o5B3qoTHxxo0CXdzF47rUhAqRoiGasJ3MlfhVnX2RBwg.JPEG.kimjieun211/6.JPG?type=w2)
<br>
<br>

### electron 패키징 부분에서 미완성<br>
terminal에 npm install -- save electron를 입력하고 package.json가서 "main" : app.js 수정하고 app.js에 교수님이 강의시간에 보여주신 코드를 짰지만 왠지 모르는 오류가 생김
![](http://postfiles3.naver.net/MjAxNzA0MzBfNTUg/MDAxNDkzNTYxODkzNTUy.LEYsREDOaAiN_V8ddIHpZXSf1nealtQNsTqQIeJpffIg.MT5uX-ZT8v7HtAYh8Sk_XCRwYmU5x92EdpsKBUUDrrIg.JPEG.kimjieun211/%EC%98%A4%EB%A5%98.JPG?type=w2)

### 사용한 bower component<br>
1. memory<br>
: input-search/paper-material/iron-flex/iron-ajax/paper-button<br>
2. note
: paper-button/iron-form/medium-editor-element
3. todolist
: paper-check-box-item/paper-button/polymer-tinymce
4. date&time
: paper-date-picker/paper-button/flip-clock
5. drawing
: paper-button/sign-here
6. photoeditor
: creative-photo-editor/vaadin-upload/paper-button
