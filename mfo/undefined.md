# 공통

<details>

<summary><strong>23년도 12월 이후 배포된 중앙라이선스 버전의 경우 JDK 최소 사양이 1.8.0_161 이상으로 변경됨</strong></summary>

* <mark style="color:green;">**발생 고객사 : 국민연금공단**</mark>
* <mark style="color:green;">**모듈 구분 : Data Gather,ETC**</mark>

## 내용

* 23년도 12월 이후 배포된 중앙 라이선스 버전의 경우, 모든 OS에서 라이선스 암/복호화 로직이 정상 동작할 수 있도록 개선되면서 JDK 최소 버전 사양이 1.8 이상에서 1.8.0\_161 이상으로 변경됨
  * 만약 JDK 버전이 1.8.0\_161 미만인 경우, \
    라이선스 업로드 시 "INVALID\_LICENSE" 에러로 인해 중앙 라이선스 등록 불가

※ 만약 JDK 버전 업그레이드가 불가능할 경우 아래와 같이 별도 조치 필요



### \[ 고객사 JDB 버전이 1.8.0\_151 미만인 경우 ]

1. 기존 {JAVA\_HOME}/jre/lib/security/local\_policy.jar 백업
2. 기존 {JAVA\_HOME}/jre/lib/security/US\_export\_policy.jar 백업&#x20;
3. jce\_policy-8\_151미만.zip 업로드 및 압축 해제&#x20;
4. 압축 해제 한 파일 내에 local\_policy.jar, US\_export\_policy.jar 파일을 {JAVA\_HOME}/jre/lib/security/ 경로에 업로드&#x20;
5. 5\. PJS 재기동

### **\[ 고객사 JDB 버전이 1.8.0\_151 이상 \~ 1.8.0\_161 미만인 경우 ]**&#x20;

1. 기존 {JAVA\_HOME}/jre/lib/security/policy/limited/local\_policy.jar 백업
2. 기존 {JAVA\_HOME}/jre/lib/security/policy/limited/US\_export\_policy.jar 백업&#x20;
3. jce\_policy-8\_151이상.zip 업로드 및 압축 해제&#x20;
4. 압축 해제 한 파일 내에 local\_policy.jar, US\_export\_policy.jar 파일을 {JAVA\_HOME}/jre/lib/security/policy/limited 경로에 업로드
5. PJS 재기동

***

◆ 관련 URL ◆

* [https://java.elex.pe.kr/2017/11/jce-180151.html](undefined.md#slave-data-gather-10-dgsctl-s1-s10)

### \[내용 관련 파일 첨부]

* &#x20;[jce\_policy-8\_151이상.zip](https://gw.ex-em.com/api/works/applets/134/docs/25642/download/117596)
* [jce\_policy-8\_151미만.zip](https://gw.ex-em.com/api/works/applets/134/docs/25642/download/117597)

</details>

<details>

<summary><strong>Connection Pool 관련 에러 로그 조치</strong></summary>

* <mark style="color:green;">**발생 고객사 : 동국대병원, 부산은행 등**</mark>
* <mark style="color:green;">**모듈 구분 : Data Gather,Repository DB**</mark>

## \[이슈 현상]

* DataGather 에러 로그에 아래와 같은 Connection Pool 관련 에러 로그가 찍혀 있다면, Repository DB에 Connection Pool이 부족하여 발생하는 이슈입니다.
  * **\[BASE CONNECTION POOL**] Connection is noe available : repo db에서 base connection pool 이 부족하여 발생하는 에러
  * \[**MGR SQL PLAN/BIND**]getRealConnectionInfo Error : 타겟 접속정보를 repo db에서 가져와야하는데 config 관련 정보를 로드하는 base connection pool 이 부족하여 로드하지 못한 에러
  * \[**CONNECTION POOLx07**] Connection is noe available : repo db에서 logging connection pool 이 부족하여 발생하는 에러

## \[이슈 원인]

* Repository DB에 Connection Pool이 부족하여 발생

## \[이슈 조치]

Slave DGServer.xml에서 설정값 변경 후 Slave DG 재기동하면 문제 현상 해소 가능

{% code overflow="wrap" %}
```
<ConnectionPool>
            <connection_pool_init_size>5</connection_pool_init_size> 
            <connection_pool_max_size>10</connection_pool_max_size> <!--repository db base connection pool 관련 설정-->
            <logging_pool_max_size>150</logging_pool_max_size> 
<!--repository db logging connection pool 관련 설정-->
<connection_pool_idle_timeout>600000</connection_pool_idle_timeout>
</ConnectionPool>
```
{% endcode %}

</details>

<details>

<summary><strong>18년 10월 Release 설치 주의사항(Data Gather,PlatformJS)</strong></summary>

* <mark style="color:green;">**모듈 구분 : Platform.JS,Data Gather**</mark>

## 내용

* 공지사항 \
  **Data Gather** \
  Data Gather-JDBC Connection 데이터 수집.(Default 값 변경)
  * Default(True>False)\_수집안함.
  * Plan/Bind/Blacking Session/Procedure/Object \
    \#주의 : Prcedure/object 는 DGServer.xml 에서 설정 해야함. \<download\_procedure\_info> \
    \<download\_objects> \
    \#Data Gather #JDBC #parameter #
* **PlatformJS** \
  RTM(SessionDetail)에서 SQL Plan 오류\
  리소스를 재사용 오류(이전에 설정된 plan hash 값으로 조회가 되는 문제 발생)로 \
  PlatformJS 패치 필요(PlatformJS/svc/www/MAXGAUGE/Exem/) \
  \[[링크](http://115.178.73.104:8080/pages/viewpage.action?pageId=33030284)]

</details>

<details>

<summary><strong>18년 10월 ->20년12월 Release 패치 시 주의사항</strong></summary>

* <mark style="color:green;">**모듈 구분 : Daemon,Data Gather,Repository DB**</mark>

## 내용

1. (Windows) Data Gather 서비스 등록 방식 변경.&#x20;
   * java\_service\_install.bat 수행을 통한 서비스 등록 방식으로 변경 됨.&#x20;
   * 기존 등록된 서비스 삭제 및 JAVA\_HOME 환경 변수 올바르게 설정 되어있는지 \
     반드시 확인 후 수행.
2. 데몬 log.conf 파일 추가.&#x20;
   * 부분 패치 (mxg\_rts obsd sndf 파일 교쳬) 진행할 경우 \
     18년 10월 버전에는 log.conf 파일이 없기 때문에 sample 디렉토리에서 log.conf 복사 필요. (log.conf 파일이 없거나 경로가 잘못 지정되어있을 경우 데몬 기동 불가.)
3. 데몬 sndf.conf 에 VERSION=39 파라미터 수동 추가.&#x20;
   * SNDF 파일 버전차이로 인하여 무한루프 발생>Data Gather 리소스 사용률 높아지는 현상에 대한 조치. (개발본부 패치 파일 작업 중.>confu 파일 위치 공유 예정.)
4. ORA\_DB\_OS\_NAME 테이블에 used\_mem\_size 지표 유/무 확인.&#x20;
   * used\_mem\_size 지표 없을 시 db\_id 별로 마지막 os\_id 값 + used\_mem\_size 지표 insert 수행.

***

### \[내용 관련 파일 첨부]

* [\[FAQ-165\]18년 10월에서 20년 12월 버전으로 패치 시 주의사항\_20210531\_v3.docx](https://gw.ex-em.com/api/works/applets/134/docs/17729/download/65152)

</details>

<details>

<summary><strong>보안공지-spring java프레임워크 관련</strong></summary>

* <mark style="color:green;">**발생 고객사 : 우리은행,이베이코리아,경남에너지,삼성SDS 등**</mark>
* <mark style="color:green;">**모듈 구분 : Platform.JS, Data Gather**</mark>

## 내용

* **\[취약점]**&#x20;
  1. Spring Core에서 발생하는 원격코드실행 취약점(CVE-2022-22965)&#x20;
  2. Spring Cloud Function에서 발생하는 원격코드실행 취약점 (CVE-2022-22963)
* **\[발생조건]**&#x20;
  1. JDK 9 이상&#x20;
  2. Spring 프레임워크 사용하는 경우&#x20;
* **\[제품 영향도]**&#x20;
  1. Data Gather / PlatformJS Spring Framework 로 개발되어 있지 않음. \
     \*해당 사항 없음 ( Maxgauge 전모델 / Intermax )&#x20;



\#spring #보안공지 #취약점 #스프링프레임워크&#x20;

***

◆ 관련 URL ◆

* [https://www.krcert.or.kr/data/secNoticeView.do?bulletin\_writing\_sequence=66592](https://www.krcert.or.kr/data/secNoticeView.do?bulletin_writing_sequence=66592)

</details>

<details>

<summary><strong>Apache Commons Text 보안 업데이트 권고 관련</strong></summary>

* <mark style="color:green;">**발생 고객사 : 빗썸코리아**</mark>
* <mark style="color:green;">**모듈 구분 : Platform.JS, Data Gather**</mark>

## 내용

### \[취약점]

1. Apache Commons Text에서 발생하는 원격 코드 실행 취약점 (CVE-2022-42889)&#x20;

### \[발생조건]

1. Apache Commons Text 1.5.0 \~ 1.9.0 버전 사용&#x20;

### \[제품 영향도]

1. Platformjs에서 Apache Commons Text 라이브러리 포함되어 있지 않음. \
   \*해당 사항 없음 ( Maxgauge 전모델 )&#x20;



\#Apache Commons Text #보안공지 #취약점

[https://krcert.or.kr/data/secNoticeView.do?bulletin\_writing\_sequence=66968](https://krcert.or.kr/data/secNoticeView.do?bulletin_writing_sequence=66968)

</details>

<details>

<summary><strong>MFO CS 4.1 타겟 서버의 logd 데몬이 LC에 의해 죽는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 한화S\&C**</mark>
* <mark style="color:green;">**모듈구분 : Daemon,Client**</mark>

## \[이슈 현상]

* MFO 4.1 타겟 서버의 logd 데몬이 LC에 의해 죽는 현상 분석 : \
  logd 로그 Error code : stop message from LC

## \[이슈 원인]

* LC 에서 인스턴스가 순차적으로 로깅을 받을 때 비교적 뒤에 있는 인스턴스들의 대기 시간이 길어지면 LC가 logd를 종료시킴

## \[이슈 조치]

* 타겟 서버의 logd.conf 에 terminate\_msg 값을 setting 해서 logd 를 kill 할지에 대해 설정
  * terminate\_msg=0 // 항상 LC의 kill 명령에 의해 종료
  * terminate\_msg=1 // DB가 down 되어 있을 경우에만 LC에서 수행하는 kill 명령어가 동작한다.
  * terminate\_msg=2 // 항상 LC의 kill 명령에 의해 종료되지 않는다.

</details>

<details>

<summary><strong>서비스로 등록 된 OBSD 실행 시 정상적으로 실행 되지 않음</strong></summary>

* <mark style="color:green;">**모듈구분 : Daemon,Data Gather**</mark>

## \[이슈 현상]

* 서비스로 등록 된 OBSD 실행 시 Side-by-side 구성이 잘못되어 \
  응용 프로그램을 실행하지 못했습니다. 메시지와 함께 구동되지 않음.

## \[이슈 원인]

* OBSD 실행 시 필요한 패키지가 없어서 발생

## \[이슈 조치]

* 문서에 포함 된 vcredist\_x64.exe 파일 설치 후 OBSD 재 실행 하시면 됩니다.

***

### \[기타 파일 첨부]

* [EXEM\_SB\_2015122401\_rts\_obsd서비스등록안됨.docx](https://gw.ex-em.com/api/works/applets/134/docs/17711/download/65134)

</details>

<details>

<summary><strong>Windows 서버에서 RTS/Data Gather Observer Debug 실행 방법</strong></summary>

* <mark style="color:green;">**모듈구분 Daemon,Data Gather**</mark>

## 내용

*   RTS Daemon Debug 실행 방법 \
    D:EXEMServerbinmxg\_rts.exe -c ORA11204 -r -D -H D:EXEMServer


* Data Gather Observer Debug 실행 방법 \
  E:EXEMData GatherSever\_S1binmxg\_obsd.exe -f E:EXEMData GatherSever\_S1confData Gathercommon.conf -i 10 -OTHERD -H E:EXEMData GatherSever\_S1



\#Windows #Observer #Debug #RTS

</details>

<details>

<summary><strong>PA>Top-N Analysis 조회 시 '0 row affected' 에러 발생</strong></summary>

* <mark style="color:green;">**발생 고객사 오렌지라이프,우리은행**</mark>
* <mark style="color:green;">**모듈구분 :**</mark> <mark style="color:green;">**Client,Repository DB**</mark>

## \[이슈 현상]

* PA>Top-N Analysis>Time windows 체크하여 조회 시 에러 발생\[BUG]

## \[이슈 현상]

* PostgreSQL Repo 에서만 발생. from 절에 alias 가 없음.

## \[이슈 조치]

1. MFOPA2\_TopNAnalysis\_bottom\_sql\_range.sql 파일 패치
2. sql 파일 수동 편집 (경로 : platformjssqlMFO\_PostgreSQL)\
   \> alias 추가( from top\_sql\_stat\_1hour x )&#x20;

링크 : [http://115.178.73.20:32798/issues/2636?tab=history\_comments ](http://115.178.73.20:32798/issues/2636?tab=history_comments)

[http://confluence.exem-oss.org/pages/viewpage.action?pageId=189923366](http://confluence.exem-oss.org/pages/viewpage.action?pageId=189923366)



</details>

<details>

<summary><strong>Last Alarm 쿼리 지연 Oracle repo서버 Cpu 부하</strong></summary>

* <mark style="color:green;">**발생 고객사 : 관세청**</mark>
* <mark style="color:green;">**모듈구분 : Data Gather,Repository DB**</mark>

## \[이슈 현상]

* ora\_alarm\_history 테이블을 full table scan으로 조회되면서 repo db 서버 부하 발생

## \[이슈 원인]

* Oracle repo는 라스트알람 로드시 파티션을 범위검색 하게되면서 \
  해당 테이블의 모든 파티션을 풀 스캔하여 cpu 점유가 높아짐

## \[이슈 조치]

* Data Gather ver.210526 부터 개선 적용 됨. \
  ora\_alarm\_history 테이블 조회시 오늘 어제 날짜의 partition key 를 지정하여 조회하도록 개선. Data Gather 버전 패치 혹은 사용버전에 맞게 쿼리만 수정하여 재빌드 필요&#x20;
  * 상세: 레드마인 Improvement #3294 #3540



\#Oracle Repo #ora\_alarm\_history # 풀스캔 #cpu부하 #알람쿼리

</details>

<details>

<summary><strong>한글 깨짐 현상 조치 가이드</strong></summary>

* <mark style="color:green;">**발생 고객사 : 건국대학교,이지웰페어 등**</mark>
* <mark style="color:green;">**모듈구분 : Platform.JS,Data Gather**</mark>

## \[이슈 현상]

* RTM / PA 에서 한글 깨지는 현상

## \[이슈 원인]

* Target DB서버의 "OS" 캐릭터셋이 수집서버의 캐릭터셋이 일치하지 않아서 \
  Sql Text 한글 깨지는 현상 발생

## \[이슈 조치]

### CASE 01. RTM을 이용하여 SQL Text 확인 시 한글이 깨지는 현상

ex) Active Sessions, Session Detail Frame > SQL Text 한글 깨짐

1. Target DB Character Set 확인 SQL> select \* from nls\_database\_parameters;
2. Postgres (PG) 의 APM\_WEB\_ENV 테이블에서 해당 db\_id의 CHARSET 확인 (default value : UTF-8) SQL> select \* from apm\_web\_env;
3. '지원 Character Set' 이미지 참조하여 APM\_WEB\_ENV 테이블의 value 컬럼 값 UPDATE 후 Commit SQL> update apm\_web\_env set value=’EUCKR’ where db\_id=1 and env\_key=’CHAR1SET’; SQL> commit;
4. PlatformJS 재기동
5. RTM 화면에서 SQL Text 출력 확인

***

### CASE 02. PA를 이용하여 SQL Text 확인 시 한글이 깨지는 현상

1. Postgres (PG) 의 APM\_DB\_INFO 테이블에서 해당 db\_id의 char\_set 확인 (default value : UTF-8) SQL> select \* from apm\_db\_info;
2. '지원 Character Set' 이미지 참조하여 APM\_DB\_INFO 테이블의 value 컬럼 값 UPDATE 후 Commit SQL> update apm\_db\_info set char\_set=’CP949’ where db\_id=1; \
   SQL> commit;
3. DG Slave 재기동
4. Postgres (PG)의 \<Schema\_name>.APM\_SQL\_LIST\_P<오늘날짜>\<DB\_ID> 테이블에서 sql\_text 확인 \
   ※ 주의 사항 \
   하루에 1번 데이터가 수집 되는데, 이미 수집되어있는 sql\_uid와 같은 sql\_uid의 쿼리는 수집되지 않음 따라서 테스트시 이전에 수행한 쿼리와 동일한 쿼리를 수행하면 다시 수집되지 않아 한글 깨짐 여부를 확인할 수 없다. \
   \*새로운 쿼리로 테스트 해볼 것.
5. PA 화면에서 SQL Text 출력 확인

***

## CASE 01, CASE 02 로 조치가 안되었을 경우

1. APM\_WEB\_ENV 테이블에서 해당 db\_id의 CHARSET 확인 (default value : UTF-8)
2. Master, Slave 의 dgsctl 파일 내용에 encoding 옵션을 1의 결과와 동일한 값으로 설정 java -Xms1024m -Xmx1024m -DG\_M -Dfile.encoding=EUCKR -jar DGServer.jar java -Xms1024m -Xmx1024m -DG\_S1 -Dfile.encoding=EUCKR -jar DGServer.jar
3. DataGather 재기동 후 확인

*   **지원 Character Set**

    <figure><img src="../.gitbook/assets/image (36).png" alt=""><figcaption></figcaption></figure>



</details>

<details>

<summary><strong>Partition 생성 안되는 현상 발생</strong></summary>

* <mark style="color:green;">**발생 고객사 : 농협라이나삼성**</mark>
* <mark style="color:green;">**모듈구분 : Data Gather,Repository DB**</mark>

## \[이슈 현상]

* 간헐적으로 Partition 생성 안되는 현상

## \[이슈 조치]

*   사이트 정기 점검 시 Partition 생성 확인 필요. \
    수동생성 방법 : MXG\_PARTITION\_CREATE 프로시져 호출

    \
    7월 Release Data Gather 에 디버깅 로그 삽입

</details>

<details>

<summary><strong>AIX 환경에서 tar 압축 / 개행문자(^M) 출력 문제 조치 방법</strong></summary>

* <mark style="color:green;">**모듈구분 : Platform.JS, Data Gather**</mark>

## \[이슈 현상]

1. AIX 에서 tar 명령어로 압축해제 안됨.
2. Data Gather/PlatformJS 파일에 개행문자(^M) 출력됨.

* Data Gather(tar)

1. tar 명령어로 압축 해제 시 tar 명령어 수행되지 않는 현상.
2. 압축 해제 된 파일 내용에 개행문자 (^M) 추가되어 출력되는 현상.

* PlatformJS(zip)

1. 압축 해제 된 파일 내용에 개행문자 (^M) 추가되어 출력되는 현상

## \[이슈 조치]

* Data Gather PlatformJS 패치 파일 사용 \
  파일 링크 : [http://115.178.73.104:8080/pages/viewpage.action?pageId=34013400](http://115.178.73.104:8080/pages/viewpage.action?pageId=34013400)



\#AIX #tar #gtar #압축 #^M #개행문자 #Data Gather #PlatformJS

</details>
