# SPRING - JUnit연동
---
## JUnit 이란?
```
JUnit(제이유닛)은 자바 프로그래밍 언어용 유닛 테스트 프레이워크이다.
JUnit은 테스트 주도 개발 면에서 중요하며 SUnit과 함께 시작된 XUnit이라는 이름의 유닛 테스트 프레임워크 계열의 하나이다.
JUnit은 컴파일 타임에 JAR로서 링크된다. 프레임워크는 JUnit 3.8 이하의 경우 junit.framework 패키지 밑에 상주하며, JUnit 4 이상의 경우 org.junit 패키지 밑에 상주한다.
```
[참조위키](https://ko.wikipedia.org/wiki/JUnit)

## JUnit 특징
* 단위 테스트 Framework 중 하나
* 문자 혹은 GUI 기반으로 실행됨
* 단정문으로 테스트 케이스의 수행 결과를 판별함(assertEquals(예상 값, 실제 값))
* 어노테이션으로 간결하게 지원함
* 결과는 성공(녹색), 실패(붉은색) 중 하나로 표시

[참조](http://www.nextree.co.kr/p11104/)

## TDD (Test Driven Development)
```
테스트 주도 개발(Test-driven development TDD)은 매우 짧은 개발 사이클을 반복하는 소프트웨어 개발 프로세스 중 하나이다. 개발자는 먼저 요구사항을 검증하는 자동화된 테스트 케이스를 작성한다. 그런 후에, 그 테스트 케이스를 통과하기 위한 최소한의 코드를 생성한다. 마지막으로 작성한 코드를 표준에 맞도록 리팩토링한다. 이 기법을 개발했거나 '재발견' 한 것으로 인정되는 Kent Beck은 2003년에 TDD가 단순한 설계를 장려하고 자신감을 불어넣어준다고 말하였다.
```
[참조](https://ko.wikipedia.org/wiki/%ED%85%8C%EC%8A%A4%ED%8A%B8_%EC%A3%BC%EB%8F%84_%EA%B0%9C%EB%B0%9C)

[TTD란 설명굳](https://gmlwjd9405.github.io/2018/06/03/agile-tdd.html)



# SPRING - 설정
---
##기본
```
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(locations="file:src/main/webapp/WEB-INF/spring/**/*-config.xml")
class TesClass
{
        @Test
	public void getConfigPathTest()
	{
	}
}
```

## JUnit 용 config.xml 
* JUnit을 실행 했을 때 호출될 설정 파일을 만든다. WAS 설정과 LOCAL에서의 설정이 달라질 수있기 때문에...

## DataSource 설정
* Spring에서 JUnit을 실행 할때 **@RunWith(SpringJUnit4ClassRunner.class)** 을 선언한다. 이 때 SpringJUnit4ClassRunner를 상속하는 ExtSpringJUnit4ClassRunner를 만든다. ExtSpringJUnit4ClassRunner의 역할은 JUnit 단위 테스트 시 사용할 datasource의 jndi 설정을 정의하는 역할을 한다.
```
public class ExtSpringJUnit4ClassRunner  extends SpringJUnit4ClassRunner{

	public ExtSpringJUnit4ClassRunner(Class<?> clazz) throws InitializationError {
		super(clazz);
		// TODO Auto-generated constructor stub
		try
		{
			binJndi();
		}
		catch(Exception e)
		{
			
		}
	}
	
	private void binJndi() throws IllegalStateException, NamingException
	{
		SimpleNamingContextBuilder builde = new SimpleNamingContextBuilder();
		builde.activate();
		
		
		JndiTemplate jt  =  new JndiTemplate();
		
		DriverManagerDataSource dm = new DriverManagerDataSource();
		
		dm.setDriverClassName("com.mysql.jdbc.Driver");
		dm.setUrl({mysql connection uri});
		dm.setUsername({user name});
		dm.setPassword({user password});
		jt.bind({jndiName}, dm);

	}
	
	
}

```
[참조1](https://ryoostar.tistory.com/103)

[참조2](https://lancerme.tistory.com/3)
  
