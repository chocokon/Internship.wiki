## Tomcat + Servlet + Eclispe
* 어제까지 eclipse + tomcat 연동 끝마쳐서 오늘부터 servlet 웹앱 개발 시작
* 기본 앱 개발 후 실행 시 런타임 에러 발생
> The APR based Apache Tomcat Native library which allows o… 
* 디버그창에 native library …..was not found..이런식으로 떠있길래 패스설정을 잘못해줬나 하고 패스 다시 설정해줬는데도 안되서 JDK , TOMCAT 재설치
* 재설치 후에도 오류 발생하여 링킹에러는 아니라고 결론, 구글에 찾아본결과 톰캣 5.5 이상부터는 이클립스와 연동시 따로 Tomcat native library dll을 받아 톰캣 bin에 넣어주어야 한다.
* 위 오류는 해결하였으나 또다른 런타임 에러 발생. 
> Failed to start component [StandardEngine[Catalina]…

* servlet mapping 의 url pattern을 *.do 로 변경하여 해결

