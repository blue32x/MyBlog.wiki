# 1.Tomcat - Spring JNDI 연동
---
## 1. 필요성
```
DB의 커넥션 정보를 웹서비스 마다 설정하는 것이 아니라 톰캣 서버에서 커넥션 정보를 관리한다.
개발자는 복잡한 DB 설정에 대한 것을 신경쓸 필요없이 이름만으로 접근 가능하다.
```
## 2. Tomcat 설정
* Server.xml 설정
* 톰캣 Server.xml의 <GlobalNamingResources> {Contents} </GlobalNamingResources> 에 아래와 같이 DB 커넥션 정보를 설정한다. 
```
<Resource name="jdbc/blablahDS"
 auth="Container"
 type="javax.sql.DataSource"
 maxActive="100" 
 maxIdle="30"
 maxWait="10000"
 validationQuery="SELECT 1"
 validationInterval="30000"
 username={USER}
 password={DBPASSWORD}
 driverClassName="com.mysql.jdbc.Driver"
 url={CONNECTION URL INFO} />
```
* Context.xml 설정
* server.xml에서 설정한 globalResource를 사용하기 위한 설정을 Context.xml에 한다. 
```
 <ResourceLink name="jdbc/blablahDS" 
               global="jdbc/blablahDS"
               type="javax.sql.DataSource" 
 />
```
* Library 설정
```
톰캣의 Library 디렉토리에 jdbc libaray 파일을 추가한다.
톰캣이 libaray 디렉토리 외의 디렉토리에 추가할 경우 톰캣의 calsspath에 해당 디렉토리 경로를 추가한다.
```
## 3. Spring 설정
* Web.xml 설정
* 아래와 같이 프로젝트의 Web.xml에 <resource-ref>을 설정하면 jdbc/blablahDS 이름으로 DB 서버에 접근할 수 있다.
```
<resource-ref>
 <description>blablahDS</description>
 <res-ref-name>jdbc/blablahDS</res-ref-name>
 <res-type>javax.sql.DataSource</res-type>
 <res-auth>Container</res-auth>
</resource-ref>
```

# 2.JNDI - MyBatis 연동
---
## 1. MyBatis란?
* [참조](https://keumjae.tistory.com/50)
```
MyBatis 는 개발자가 지정한 SQL, 저장프로시저 그리고 몇가지 고급 매핑을 지원하는 퍼시스턴스 프레임워크이다.
MyBatis 는 JDBC 코드와 수동으로 셋팅하는 파라미터와 결과 매핑을 제거한다.
MyBatis 는 데이터베이스 레코드에 원시타입과 Map 인터페이스 그리고 자바 POJO 를 설정하고 매핑하기 위해
XML 과 애노테이션을 사용할 수 있다.
```

## 2. 설정
* 의존성 설정 프로젝트의 pom.xml에 아래와 같은 의존성을 설정한다.
```
<!-- MyBatis -->
<dependency>
<groupId>org.mybatis</groupId>
<artifactId>mybatis</artifactId>
<version>3.5.1</version>
</dependency>
```
* myBatis config.xml 
* 아래의 설정을 참고한다.
```
<configuration>
  <environments default="development">
    <environment id="development">
      <transactionManager type="JDBC"/>
      <dataSource type="JNDI">
       	<property name="data_source" value="java:comp/env/jdbc/blablahDS"/>
      </dataSource>
    </environment>
  </environments>
  <mappers>
    <mapper resource="mappers/CompanyMapper.xml"/>
    <mapper resource="mappers/OrderMapper.xml"/>
  </mappers>
</configuration>
```
* mapper.xml
* 앞 서 설정한 config.xml에서 mapper라는 것을 설정했는데 아래와 mapper의 설정은 아래와 같다.
* mapper는 스프링에서 dao 구현체의 역할은 한다고 보면 될 것같다.
```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
  PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.Practice.MyBlog.dao.OrderDao">
  
  <insert id="insertOrder"  parameterType="com.Practice.MyBlog.service.dto.OrderContentsIO">
  INSERT INTO COMPANY_INFO_DETAIL 
  (	 OCCUR_DATE
  	,COMPANY_ID
  	,COST
  	,LAST_CHANGE_TIMESTAMP
  ) 
  VALUES(
    #{orderDt}
  , #{companyId}
  , #{SumOfPrice}
  , #{lastChngTmstmp}
  )
  </insert>
  
  <select id="inqueryOrderContents" resultType="com.Practice.MyBlog.service.dto.OrderContentsIO" parameterType="com.Practice.MyBlog.service.dto.OrderContentsIO">
    SELECT OCCUR_DATE AS oderDate
          ,COMPANY_ID AS companyId
          ,COST AS SumOfPrice
          ,LAST_CHANGE_TIMESTAMP AS lastChngTmstmp
    FROM COMPANY_INFO_DETAIL
    WHERE 1=1
    AND OCCUR_DATE BETWEEN #{orderStartDt} AND #{orderEndDt}
    <if test="companyId != null and companyId != ''">
    AND COMPANY_ID= #{companyId}
    </if>
    <if test="companyTelNbr != null and companyTelNbr != ''">
    AND COMPANY_TEL_NUMBER = #{companyTelNbr}
    </if>
  </select>
  
</mapper>
```