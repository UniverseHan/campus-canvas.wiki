* File Structure
* Life Cycle
* Draw Scene
* User Interface
* [Development Stack](Development Stack)

# File Structure
# Life Cycle
CC의 전체적인 생명주기는 /js/GameFramework.js 에서 설정이 된다. 파일이 로드되는 순간 HTML의 [load](https://developer.mozilla.org/en-US/docs/Web/Events/load)이벤트와 
[unload](https://developer.mozilla.org/en-US/docs/Web/Events/unload)이벤트를 다음처럼 설정한다. 
HTML에서 제공하는 이벤트들은 [여기](https://developer.mozilla.org/en-US/docs/Web/Events)참조.

```javascript
window.addEventListener("load", onPageLoadComplete, false);
window.addEventListener("unload", onGameDestroy, false);
```

## 초기화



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