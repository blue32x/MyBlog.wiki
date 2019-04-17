# 이슈
---
## 1. CORS 이슈
### - COR란?
[참조](https://zamezzz.tistory.com/137)
### CORS 처리 
```
현재 프로젝트 구조는 http://localhost:3000으로 프론트 웹페이지가 기동하고 있고,
http://localhost:8080으로 백엔드 서버가 기동하고 있다. 
SOP(Same Origin Policy) 동일출처정책을 위반하기 때문에 앞 서 언급했던 CORS 표준에 맞춰서 처리 해야한다. 
```
### 처리방법
1. 프론트 PROXY 처리 --> server에서 처리하는 것이 맞는 것 같아서 선택안함.
2. 백엔드 서버에서 응답 시 헤더에 다음을 셋팅한다.
```
ex)
Access-Control-Allow-Origin: http://foo.example

Access-Control-Allow-Methods: POST, GET, OPTIONS

Access-Control-Allow-Headers: X-PINGOTHER

```

## 2. Spring Json return  이슈
1. **406** 오류
```
현재 사용하는 spring의 버전이 3.xx 이다. 3.xx 의 경우  controller에서 @responseBody annotation을 사용했을 때
http 406 오류가 발생할 수 있다.
```
2. 해결 방법
```
3.xx 아래 링크를 참고 하여 처리
 - jacson dependency 설정
 - method 위에 produces="application/json" 추가
 - mvc-config에 mvc:annotation-driven 설정 추가.
4.xx 
```
[참조](https://m.blog.naver.com/PostView.nhn?blogId=javaking75&logNo=220087537903&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F)