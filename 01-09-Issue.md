## 1. bash 를 이용해 프로젝트 github 에 업로드
* 로컬의 새로운 디렉토리에 있는 프로젝트를 github에 업로드시 git pull ~ --allow-unrelated-histories 를 통해 먼저 merge 후 push
* 프로젝트 하위 폴더에 .git 파일이 존재하는 경우 github 리포지토리에서 빈 폴더로 인식 -> 삭제

## 2. Maven
* 라이브러리 자동 관리 툴. 프로젝틀 개발하면서 필요한 라이브러리들과 또 그 라이브러리들에 필요한 라이브러리까지 자동으로 설치, 업데이트 해주는 관리도구

* Maven Plugin
* Maven 의 모든 기능은 plugin으로 수행
* Maven은 플러그인을 구동해주는 프레임워크
* Mvn plugin:goal 형태로 플러그인 실행(ex mvn clean:goal)
* 여러 goal을 묶어서 lifecycle phase로 만들어 실행 

* Maven Project object model
* 프로젝트에 대한 모든 설정, 의존성정보를 담고 있는 xml 문서(프로젝트당 1개)
* 프로젝트에 사용할 라이브러리를 dependency로 정의만 해두면 메이븐이 자동으로 라이브러리 검색, 추가
> 예
```
<dependency> 
<groupId>junit</groupId> 
<artifactId>junit</artifactId> 
<version>4.8.2</version> 
<scope>test</scope> 
</dependency>
```

* Maven POM 구조
```
<name>mave_demo_proj_2</name>	//프로젝트 이름
  <url>http://maven.apache.org</url>	// 사이트 URL
  
  <groupId>OhJiSoo</groupId>		//프로젝트 그룹 ID
  <artifactId>mave_demo_proj_2</artifactId>	//프로젝트 Artifact ID 설정
  <version>0.0.1-SNAPSHOT</version> //버전설정
  <packaging>jar</packaging>//패키징 타입 설정(패키징하여 생성할 파일 포맷, jar/war..)

  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>

  <dependencies>	//이 프로젝트에 의존하는 다른 프로젝트 정보
    <dependency>	//의존하는 프로젝트의 POM 정보 기술
      <groupId>junit</groupId>	//의존하는 프로젝트 그룹ID
      <artifactId>junit</artifactId>	//의존하는 프로젝트 artifact Id
      <version>3.8.1</version>	//의존하는 프로젝트 버전
      <scope>test</scope>	//의존 범위(compile,runtime,provided,test)
    </dependency>
  </dependencies>
```
* Maven 라이프사이클
* 프로젝트 생성에 필요한 단계 과정
* maven에서 정의하고 있는 빋드 순서, 원하는 단계까지만 수행 가능
* Clean – Default - site 로 구성
   > * Clean : 이전 빌드시 생성되었던 산출물 삭제<br>
   > * Default : 프로젝트 배포절차<br>
   > *Validate : 프로젝트 검사, 필요한 모든 정보가 사용가능한지 확인<br>
   > * Compile : 프로젝트의 소스코드 컴파일<br>
   > * Test : 유닛 테스트 수행 (테스트 실패시 빌드 실패로 처리) <br>
   > * Pacakge : 컴파일된 소스 코드와 리소스들 패키지로 생성(for jar 배포) <br>
   > * Verify : 통합 테스트 결과 검사, 품질 기준을 충족하는지 확인<br>
   > * Install : 패키지를 로컬 저장소에 설치<br>
   > * Deploy : 만들어진 package를 원격 저장소에 release<br>
   > * Site : 프로젝트 문서화 절차<br>

* POM 정보 찾기
http://mvnrepository.com 에서 필요한 라이브러리의 POM 검색 가능

* Maven 설치 Issue
1. Maven 설치 후 Path 설정 후 cmd 에서 mvn –version 실행시 JAVA_HOME Path 관련 에러 발생 -> set JAVA_HOME=(jdk경로) 로 해결

2. Maven project 생성 후 Maven으로 배포해줄떄 No compiler is provided in this environment 오류 발생 -> Preference 설정에서 eclipse 에 있는 default JRE 대신 jdk 로 변경하여 해결

* Maven 프로젝트 개발 Issue
* Maven web project 생성시 java src 디렉토리가 default 로 생성되지 않는다.
	직접 생성해주어 해결
* Servlet 파일은 반드시 java src 디렉토리에 위치해야함


## 3. Servlet
* 어제만든 로그인 시스템 다시 한번 살펴봄
* html 페이지에서 입력한 아이디, 비밀번호를 json  형태로 출력해주는데, 출력 페이지 주소가 web.xml에서 정의한 url이 아니고 서블릿 클래스에 접근해서 보여주고있었음
* 아마 멘토님께서 말씀하신 그냥 클라이언트에서 받은데이터를 보여준것에 불과하다는말씀이 이것인것같다.
