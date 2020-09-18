#### 1. 테이블마다 VO만들어주기

#### 2. DAO만들어주기

#### 3. Config.xml파일 만들어주기

(1) DTD configuration 붙여넣기
```xml
<!DOCTYPE configuration
 PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
 "http://mybatis.org/dtd/mybatis-3-config.dtd">
```

(2) typeAlias
- type에는 클래스명을 등록하기 


(3) dataSource
- UNPOOLED
- POOLED
- JNDI : 

(4) property
- 미리 Connection을 만들기 위해서는 오라클 정보를 넘겨줘야 한다. 
- 이때, 필요한 디폴트 정보가 8개다. 

```xml
<property name="driver" value="oracle.jdbc.driver.OracleDriver/>
<property name="url" value="jdbc:oracle:thin:@211.238.142.181:1521:XE"/>
<property name="username" value="hr"/>
<property name="password" value="happy"/>
```

(5) mappers
- SQL문장의 위치를 등록
- 자체 폴더에 존재하면 resource사용한다.
  - 이때 중요한 것이 경로명이다.
- 원격으로 가져오게 되면 url을 사용하게 된다.
- 마이바티스나 스프링같은 경우는 경로명이 자동인식하는 위치가 있는데 이것이 바로 src이다. 
```xml
<mapper resource="com/sist/dao/recipe-mapper.xml"/>
<mapper resource="com/sist/dao/chef-mapper.xml"/>
```



#### 4. VO마다 mapper만들어주기
(1) DTD mapper 붙여넣기
```XML 
<!DOCTYPE mapper
 PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
 "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
```

(2) mapper
- SQL을 저장하는 위치
- namespace는 XML에서 package에 해당하는 부분이다. 
- (cache-ref | cache | resultMap* | parameterMap* | sql* | insert* | update* | delete* | select*)+
  - ```*``` 가 붙어 있으면 0번 이상을 사용할 수 있는 것들임
  - ```|``` 가 붙어 있으면 필요한 부분만 사용이 가능하다는 뜻이다. 
  - ```resultMap``` : 컬럼명과 VO에 등록된 변수명이 다를 경우에 매칭시킬 수 있게 해준다. (JOIN시 사용됨)
  - ```parameterMap``` : PL/SQL (PROCEDURE)에서 사용됨
  - ```sql``` : 반복적으로 수행되는 부분들을 모아서 재사용을 할 때 사용한다. 
  - ```insert``` : 데이터를 추가할 때 사용
  - ```update``` : 데이터를 수정할 떄 사용
  - ```delete``` : 데이터를 삭제할 때 사용
  - ```select``` : 데이터를 검색할 때 사용
- XML코드는 HTML과 다르게 대소문자를 구분하기 때문에 유의해서 써야한다.
- 마이바티스의 단점은 태그 하나에 여러개의 SQL문장을 사용할 수 없다는 점이다. 
  - 태그 하나당, 1개의 SQL문장을 작동한다. 
- SQL문장 뒤에 ```;```을 사용하면 오류가 난다.
- 데이터값을 설정할 때 ```?```를 사용하면 안되고, ```#{empno}```형식으로 사용해야 한다. 
  - ```#{empno}``` : 일반 데이터값을 받을 때 #을 사용한다.(=```getEmpno()```)
  - ```${empno}``` : 컬럼명이나 테이블명을 줄 때 $를 사용한다.
- 모든 태그들은 필수적으로 사용해야 하는 속성이 있다.
  - id : 중복이 없어야 한다. id를 가지고 SQL문장을 찾아야 하기 때문이다.
     - 키와 값으로 이루어진 Map형식으로 저장되기 때문에 키에 해당하는 id는 중복이 되어서는 안된다.
```xml
<mapper namespace="com.sist.dao.recipe-mapper">

</mapper>
```

(2) select
- ```id``` : 식별자
  - select문장이 여러개이기 때문에 특정 SQL문장을 찾아서 사용하기 위해서 필요한 데이터
- ```resultType```
  - SQL문장을 실행했을 때 결과값을 받는 클래스나 데이터 타입을 등록하는 것
  - ```selectList``` : VO를 받아서 ArrayList에 add()
  - ```selectOne``` : VO 1개만 받는 것
- ```parameterType``` : ```?```에 값을 첨부하는 역할을 함
  ```xml
  <select id="aaa" resultType="EmpVO" parameterType="int">
    SELECT * FROM emp
    WHERE empno=#{empno} AND ename=#{ename}     <!-- vo.getEmpno() vo.getEname()-->
  </select>
  ```
  - 만약에 VO에 없는 데이터값(여러개)이 들어간다면, java.util.Map을 통해서 값을 모아서 넣어줘야 한다.