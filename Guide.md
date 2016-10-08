* Life Cycle
* Draw Scene
* User Interface
* (Development Stack)[Development Stack]

# Game Life Cycle
# Draw Scene
# User Interface

# 의존성 관리
현재 Campus Canvas는 의존성 관리를 html페이지에서 
``` html 
<script href='...'></script> 
```

형식을 사용합니다. 점점 내용이 많아질수록 이러한 의존성 관리는 좋지 않기 때문에 의존성 관리 모듈을 사용하려고 합니다. 다음과 같은것을 고려하고 있습니다.

* WebPack
* CommonJs

### 의존성 관리에 대한 네이버 D2의 글
http://d2.naver.com/helloworld/12864

### Naver D2의 webpack에 대한 글
http://d2.naver.com/helloworld/0239818