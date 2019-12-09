## 배경
* 사용자가 주문한 목록을 나타내는 Order 클래스를 생성하였다. 그 후, 서버를 실행시켜보니 알 수 없는 에러 메시지가 출력되었다.
  * Order 클래스 <br/>

    <a href='https://ifh.cc/v-6ikvt' target='_blank'><img src='https://ifh.cc/g/6ikvt.jpg' border='0'>

  * 서버 실행 시 출력된 에러 메시지

    <a href='https://ifh.cc/v-qepCc' target='_blank'><img src='https://ifh.cc/g/qepCc.jpg' border='0'>
    <a href='https://ifh.cc/v-GL7Rb' target='_blank'><img src='https://ifh.cc/g/GL7Rb.jpg' border='0'>
    <a href='https://ifh.cc/v-tEHtF' target='_blank'><img src='https://ifh.cc/g/tEHtF.jpg' border='0'>
    <a href='https://ifh.cc/v-vkK8R' target='_blank'><img src='https://ifh.cc/g/vkK8R.jpg' border='0'>

* 찾아보니 Order는 MySQL의 예약어이고, **MySQL 예약어는 테이블명 또는 필드명으로 사용할 수 없어** 생기는 에러였다.
    * [MySQL 8.0 Keywords and Reserved Words](https://dev.mysql.com/doc/refman/8.0/en/keywords.html)(`(R)` 로 표시된 단어가 예약어. )

    * MySQL 예약어인 ORDER

        <a href='https://ifh.cc/v-zmBrJ' target='_blank'><img src='https://ifh.cc/g/zmBrJ.jpg' border='0'>
 
* 테이블명 또는 컬럼명을 변경할 수도 있지만, 예약어를 아예 사용할 수 없도록 막아놓았는지 궁금했음..
<br/> <br/> <br/>

## MySQL 예약어를 테이블명 또는 컬럼명으로 사용하는 방법
* 두 가지 방법 중 하나만 택해서 사용하면 된다.

### 1. @Table 어노테이션의 name 속성 설정하기
* ```@Table(name = "`order`")``` 

    <a href='https://ifh.cc/v-EZd6P' target='_blank'><img src='https://ifh.cc/g/EZd6P.jpg' border='0'>

* ```@Table(name = "\\"order\\"")```

    <a href='https://ifh.cc/v-71rOr' target='_blank'><img src='https://ifh.cc/g/71rOr.jpg' border='0'>

* ```@Table(name = "[order]")```
   
    <a href='https://ifh.cc/v-G6LMH' target='_blank'><img src='https://ifh.cc/g/G6LMH.jpg' border='0'>


### 2. properties 파일 설정하기
* application.properties 파일에 `spring.jpa.properties.hibernate.globally_quoted_identifiers=true` 를 추가한다.

    <a href='https://ifh.cc/v-jc2Or' target='_blank'><img src='https://ifh.cc/g/jc2Or.jpg' border='0'>

<br/>

## 참고자료
- [https://dev.mysql.com/doc/refman/8.0/en/keywords.html](https://dev.mysql.com/doc/refman/8.0/en/keywords.html)
- [https://stackoverflow.com/questions/2224503/creating-field-with-reserved-word-name-with-jpa](https://stackoverflow.com/questions/2224503/creating-field-with-reserved-word-name-with-jpa)
- 코맥의 마크다운 지식
