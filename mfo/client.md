# Client

<details>

<summary><strong>Report 출력 시 event_version 조인 키 누락으로 잘못된 데이터 출력 되는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 현대카드**</mark>

## **\[이슈 현상]**

*   Report 출력 결과와 PA > Trend Analysis > Long-Term Trend 조회 결과가 다른 현상

    <figure><img src="../.gitbook/assets/image (4).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

## **\[이슈 원인]**

* Report 출력 쿼리 내에 event\_version 조인 키 누락으로 인해 초기 event\_version 기준으로 report가 출력 되어 실제 데이터와 다르게 출력

## **\[이슈 결과]**

report 추출 쿼리의 where 절에 event\_version 조인 키 추가 시, report 데이터 정상 출력 \
예시) and x.event\_version = y.event\_version

* 향후 조치 \
  다음 Release 에서 아래의 report 관련 쿼리 내에 event\_version 조인 키 포함하여 수정 반영 예정
  * MFOPA2\_Report\_Daily\_PerformanceTrend\_Wait.sql&#x20;
  * MFOPA2\_Report\_Long\_Term\_Wait.sql&#x20;
  * MFOPA2\_Report\_Long\_Term\_Wait\_TimeWindow.sql

</details>

<details>

<summary><strong>PG 9.6 → PG 15 업그레이드 시 SQL Elapsed Time 조회 안되는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 우리은행, KG모빌리언스**</mark>

## **\[**&#xC774;슈 현&#xC0C1;**]**

* PG 9.6 → PG15 업그레이드 이후 RTM > SQL Elapsed Time > Instance ALL 상태에서 드래그 했을 때 데이터 조회 안됨
* \[PJS 에러 로그]&#x20;

{% code overflow="wrap" %}
```
[11:19:05.672][ERROR] PSQLException -> 오류: 숫자 뒤에 쓸모 없는 값이 더 있음, "68354.43037974683u" 부근 Position: 1406 [11:19:05.672][ERROR] org.postgresql.core.v3.QueryExecutorImpl.receiveErrorResponse(QueryExecutorImpl.java:2412) [11:19:05.672][ERROR] org.postgresql.core.v3.QueryExecutorImpl.processResults(QueryExecutorImpl.java:2125) [11:19:05.672][ERROR] org.postgresql.core.v3.QueryExecutorImpl.execute(QueryExecutorImpl.java:297) [11:19:05.672][ERROR] org.postgresql.jdbc.PgStatement.executeInternal(PgStatement.java:428) [11:19:05.672][ERROR] org.postgresql.jdbc.PgStatement.execute(PgStatement.java:354) [11:19:05.672][ERROR] org.postgresql.jdbc.PgPreparedStatement.executeWithFlags(PgPreparedStatement.java:169) [11:19:05.672][ERROR] org.postgresql.jdbc.PgPreparedStatement.execute(PgPreparedStatement.java:158) [11:19:05.672][ERROR] com.zaxxer.hikari.pool.ProxyPreparedStatement.execute(ProxyPreparedStatement.java:44) [11:19:05.672][ERROR] com.zaxxer.hikari.pool.HikariProxyPreparedStatement.execute(HikariProxyPreparedStatement.java) [11:19:05.672][ERROR] exem.db.QueryRunnable.procDefaultQueryExecute(QueryRunnable.java:4015) [11:19:05.672][ERROR] exem.db.QueryRunnable.run(QueryRunnable.java:2760) [11:19:05.672][ERROR] java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149) [11:19:05.672][ERROR] java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624) [11:19:05.672][ERROR] java.lang.Thread.run(Thread.java:748)
```
{% endcode %}

## **\[**&#xC774;슈 원&#xC778;**]**

* ALL로 SQL Elapsed List 연계 시 union all 쿼리에 띄어쓰기가 없어 에러가 발생

## **\[**&#xC774;슈 조&#xCE58;**]**

* union all 넣을 때 구분되도록 띄어쓰기 추가
* {PlatformJS}/svc/www/MAXGAUGE/RTM/Frame/SQLElapsedList.js 파일 수정
* 23년 6월에 최초 확인되어 수정되었으므로, \
  Client 18년 8월 \~ 23년 6월 버전의 경우 PG 15 버전 업그레이드 시 QS팀 문의 필요

## **\[기타 내용]**

패치 파일 배포 링크

* 우리은행
  * [Client 버전 5.3.3.181010.01, 5.3.3.181010.39](https://doc.clickup.com/25540965/p/h/rbeb5-2007678/9964cff3a1e910a)
  * [Client 버전 5.3.3.200831.01, 5.3.3.201120.01 ](https://doc.clickup.com/2554096/p/h/rbeb5-2010698/78e3ff4c3d8a6e7):
* KG모빌리언스
  * [Client 버전 5.3.3.220429.01](https://doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6)

◆ 관련 URL ◆

* [https://app.clickup.com/t/86eqtx6ra  ](https://app.clickup.com/t/86eqtx6rahttps:/doc.clickup.com/25540965/p/h/rbeb5-2007678/9964cff3a1e910ahttps:/doc.clickup.com/2554096/p/h/rbeb5-2010698/78e3ff4c3d8a6e7https:/app.clickup.com/t/866b196q4https:/doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6)
* [https://doc.clickup.com/25540965/p/h/rbeb5-2007678/9964cff3a1e910a  ](https://app.clickup.com/t/86eqtx6rahttps:/doc.clickup.com/25540965/p/h/rbeb5-2007678/9964cff3a1e910ahttps:/doc.clickup.com/2554096/p/h/rbeb5-2010698/78e3ff4c3d8a6e7https:/app.clickup.com/t/866b196q4https:/doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6)
* [https://doc.clickup.com/2554096/p/h/rbeb5-2010698/78e3ff4c3d8a6e7  ](https://app.clickup.com/t/86eqtx6rahttps:/doc.clickup.com/25540965/p/h/rbeb5-2007678/9964cff3a1e910ahttps:/doc.clickup.com/2554096/p/h/rbeb5-2010698/78e3ff4c3d8a6e7https:/app.clickup.com/t/866b196q4https:/doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6)
* [https://app.clickup.com/t/866b196q4  ](https://app.clickup.com/t/86eqtx6rahttps:/doc.clickup.com/25540965/p/h/rbeb5-2007678/9964cff3a1e910ahttps:/doc.clickup.com/2554096/p/h/rbeb5-2010698/78e3ff4c3d8a6e7https:/app.clickup.com/t/866b196q4https:/doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6)
* [https://doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6](https://app.clickup.com/t/86eqtx6rahttps:/doc.clickup.com/25540965/p/h/rbeb5-2007678/9964cff3a1e910ahttps:/doc.clickup.com/2554096/p/h/rbeb5-2010698/78e3ff4c3d8a6e7https:/app.clickup.com/t/866b196q4https:/doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6)

[ ](https://doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6)

</details>

<details>

<summary><strong>PG 9.6 → PG 15 업그레이드 시 SQL Elapsed Time 조회 안되는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 우리은행, KG모빌리언스**</mark>

## \[이슈 현상]

PG 9.6 → PG15 업그레이드 이후 RTM > SQL Elapsed Time > Instance ALL 상태에서 드래그 했을 때 데이터 조회 안됨

**\[PJS 에러 로그]**&#x20;

{% code overflow="wrap" %}
```
[11:19:05.672][ERROR] PSQLException -> 오류: 숫자 뒤에 쓸모 없는 값이 더 있음, "68354.43037974683u" 부근 
Position: 1406 
[11:19:05.672][ERROR] org.postgresql.core.v3.QueryExecutorImpl.receiveErrorResponse
(QueryExecutorImpl.java:2412) 
[11:19:05.672][ERROR] org.postgresql.core.v3.QueryExecutorImpl.processResults
(QueryExecutorImpl.java:2125) 
[11:19:05.672][ERROR] org.postgresql.core.v3.QueryExecutorImpl.execute
(QueryExecutorImpl.java:297) 
[11:19:05.672][ERROR] org.postgresql.jdbc.PgStatement.executeInternal
(PgStatement.java:428) 
[11:19:05.672][ERROR] org.postgresql.jdbc.PgStatement.execute
(PgStatement.java:354) 
[11:19:05.672][ERROR] org.postgresql.jdbc.PgPreparedStatement.executeWithFlags(PgPreparedStatement.java:169) 
[11:19:05.672][ERROR] org.postgresql.jdbc.PgPreparedStatement.execute(PgPreparedStatement.java:158) [11:19:05.672][ERROR] com.zaxxer.hikari.pool.ProxyPreparedStatement.execute
(ProxyPreparedStatement.java:44) 
[11:19:05.672][ERROR] com.zaxxer.hikari.pool.HikariProxyPreparedStatement.execute
(HikariProxyPreparedStatement.java) 
[11:19:05.672][ERROR] exem.db.QueryRunnable.procDefaultQueryExecute(QueryRunnable.java:4015) [11:19:05.672][ERROR] exem.db.QueryRunnable.run(QueryRunnable.java:2760) [11:19:05.672][ERROR] java.util.concurrent.ThreadPoolExecutor.runWorker
(ThreadPoolExecutor.java:1149) 
[11:19:05.672][ERROR] java.util.concurrent.ThreadPoolExecutor$Worker.run
(ThreadPoolExecutor.java:624) 
[11:19:05.672][ERROR] java.lang.Thread.run(Thread.java:748)
```
{% endcode %}

## \[이슈 원인]

* ALL로 SQL Elapsed List 연계 시 union all 쿼리에 띄어쓰기가 없어 에러가 발생

## \[이슈 조치]

* union all 넣을 때 구분되도록 띄어쓰기 추가해줌
  * {PlatformJS}/svc/www/MAXGAUGE/RTM/Frame/SQLElapsedList.js 파일 수정
* 23년 6월에 최초 확인되어 수정되었으므로, Client 18년 8월 \~ 23년 6월 버전의 경우 PG 15 버전 업그레이드 시 QS팀 문의 필요

## \[기타 내용]

패치 파일 배포 링크

* **우리은행**
  * [Client 버전 5.3.3.181010.01, 5.3.3.181010.39](https://doc.clickup.com/25540965/p/h/rbeb5-2007678/9964cff3a1e910a)&#x20;
  * [Client 버전 5.3.3.200831.01, 5.3.3.201120.01](https://doc.clickup.com/2554096/p/h/rbeb5-2010698/78e3ff4c3d8a6e7)&#x20;
* **KG모빌리언스**
  * [Client 버전 5.3.3.220429.01](https://doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6)

***

◆ 관련 URL ◆

* [https://app.clickup.com/t/86eqtx6ra  ](https://app.clickup.com/t/86eqtx6rahttps:/doc.clickup.com/25540965/p/h/rbeb5-2007678/9964cff3a1e910ahttps:/doc.clickup.com/2554096/p/h/rbeb5-2010698/78e3ff4c3d8a6e7https:/app.clickup.com/t/866b196q4https:/doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6)
* [https://doc.clickup.com/25540965/p/h/rbeb5-2007678/9964cff3a1e910a  ](https://app.clickup.com/t/86eqtx6rahttps:/doc.clickup.com/25540965/p/h/rbeb5-2007678/9964cff3a1e910ahttps:/doc.clickup.com/2554096/p/h/rbeb5-2010698/78e3ff4c3d8a6e7https:/app.clickup.com/t/866b196q4https:/doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6)
* [https://doc.clickup.com/2554096/p/h/rbeb5-2010698/78e3ff4c3d8a6e7  ](https://app.clickup.com/t/86eqtx6rahttps:/doc.clickup.com/25540965/p/h/rbeb5-2007678/9964cff3a1e910ahttps:/doc.clickup.com/2554096/p/h/rbeb5-2010698/78e3ff4c3d8a6e7https:/app.clickup.com/t/866b196q4https:/doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6)
* [https://app.clickup.com/t/866b196q4  ](https://app.clickup.com/t/86eqtx6rahttps:/doc.clickup.com/25540965/p/h/rbeb5-2007678/9964cff3a1e910ahttps:/doc.clickup.com/2554096/p/h/rbeb5-2010698/78e3ff4c3d8a6e7https:/app.clickup.com/t/866b196q4https:/doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6)
* [https://doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6](https://app.clickup.com/t/86eqtx6rahttps:/doc.clickup.com/25540965/p/h/rbeb5-2007678/9964cff3a1e910ahttps:/doc.clickup.com/2554096/p/h/rbeb5-2010698/78e3ff4c3d8a6e7https:/app.clickup.com/t/866b196q4https:/doc.clickup.com/25540965/p/h/rbeb5-1499180/f36c868368c9cd6)

</details>

<details>

<summary><strong>File Alert Log 확장자 없이 등록하는 방법 가이드</strong></summary>

* <mark style="color:green;">**발생 고객사 : 농협생명**</mark>

## \[이슈 현상]

* File Alert 등록 시 crs,asm,css 확장자 이외는 파일 등록 불가

## \[이슈 원인]

* File Alert Log 등록 시 crs,asm,css 이외 확장자 제한

## \[이슈 조치]

*   apm\_web\_env 테이블 업데이트하여 File Alert Log 확장자 (crs,asm,css) 제한 없이 등록 가능

    UPDATE apm\_web\_env SET value = NULL WHERE env\_key = 'CONFIG\_ALERT\_FILELOG\_VAILD\_KEY';

</details>

<details>

<summary><strong>23년 11월 버전 PG Repo 환경에서 PA > Performance Trend > Wait Class time 비정상 출력</strong></summary>

* <mark style="color:green;">**발생 고객사 : EXEM**</mark>

## \[이슈 현상]

* 23년 11월 PG Repo 환경에서 PA > Performance Trend > 1분 Trend 화면의 차트와 History Information 팝업에서 ON\_CPU를 제외한 모든 wait\_class 데이터가 0.00 으로 잘못 표현됨.

## \[이슈 원인]

* MFOPA2\_PT\_trendSrc\_WaitClass.sql로 응답 받은 Wait Class 데이터 중 wait\_class\_no을 이용하여 값을 매칭 후 차트를, 그리고 해당 값들이 History Information의 그리드에 그대로 사용 되는데 number 타입으로 응답 받아야하는 wait\_class\_no가 PG Repo에서는 dataType이 int64이지만 string으로 응답 되어 값이 제대로 매칭되지 않아 0.00으로 보여짐



* PG (Bigint, int64)가 문자열로 전달되는 이유 : PG (Bigint, int64) 컬럼 형태의 데이터를 전송할때는 과거 자바스크립트에서 BigInt 데이터를 처리 시, overflow 이슈가 발생하여 "문자열"로 데이터를 전달하기로 약속이 되어있는 것으로 확인 됨

## \[이슈 조치]

* sql 수정으로, wait\_class\_no가 number 타입이 되도록 수정 \[[패치 파일 다운로드](https://doc.clickup.com/25540965/p/h/rbeb5-1692358/e3c0e55684c505e)]&#x20;

</details>

<details>

<summary><strong>RTM 성능저하 현상시 확인사항</strong></summary>

## 내용

* 실시간 화면/조작이 느린 현상 항목 : 네크워크패킷량/CPU/MEM 체크
  * 첨부 자료는 정상적인 범위의 자료 입니다. 문제 발생시 데이터 비교 및 \[서.데]로 연락주시기 바랍니다.

***

### \[내용 관련 파일 첨부]

* [session\_count별\_RTM\_response\_20170724\_v2.pptx](https://gw.ex-em.com/api/works/applets/134/docs/17772/download/65131)

</details>

<details>

<summary><strong>RTM Instance List 활성화 스펙</strong></summary>

## 내용

*   RTM 상단의 Instance List 활성/비활성화 기준은 네비게이션 그룹선택 기준이다. \
    그룹 선택 시, \
    OVERALL - Instance List 모두 선택(활성) \
    Default - Default그룹에 속한 Instance 활성

    <figure><img src="../.gitbook/assets/image (18).png" alt=""><figcaption></figcaption></figure>



\#OVERALL #Instance #Default #RTM

</details>

<details>

<summary><strong>Active session 에서 스키마 명에 [] 포함해서 나오는 세션의 의미</strong></summary>

## 내용

* active session에서 스키마 명에 \[] 포함해서 나오는 세션은 무엇인지? \
  해당 세션은 v$session에서 스키마가 null로 표시되는 세션.&#x20;
* active session에 스키마가 null인 경우 스키마 명에 \[UserName]으로 보여지도록 개선 \
  RTM 에서만 적용 / PA 적용 예정.

</details>

<details>

<summary><strong>SMS, Mail 사용시 주의 사항</strong></summary>

## 내용

* 8R->12R 패치시, 기존 sms 설정을 유지 하고자 할 경우, \
  SMS 파일 위치( confu ->SVC )변경으로 인하여, 백업한 sms.xml 파일을 SVC 폴더로 복사하여야 함&#x20;
* 반드시 sample\_sms.jar ->sms.jar 로 변경해야 함\
  추후 default 로 sms.jar 명으로 사용하도록 요청

</details>

<details>

<summary><strong>18C 데몬 - 지원 범위 공지 및 인스턴스 등록 방법</strong></summary>

## 내용

* 18c 데몬 설치 시 Instance 등록방법&#x20;
  * DB Version>12c 선택&#x20;
  * 1810 Release 부터, 18C 지원&#x20;
  * Linux, Aix, HP, SUN, Windows
* [18c 데몬 다운로드 링크](http://115.178.73.104:8080/pages/viewpage.action?pageId=33030180)

\#18c #RTS #Daemon #Configuration

</details>

<details>

<summary><strong>Chrome 최신 버전에 따른 MFO 지원 Spec 변경 사항</strong></summary>

## 내용

1. 푸시 알람 팝업(Push Notification) 기능 사용 불가\
   ( Chrome 버전 59.xx \~ 사용 불가 )
2. https(SSL 인증) 지원 불가 \
   ( 58.xx \~ 62.xx 까지 사용 불가. ) \
   Chrome 브라우저에서 버전에 따른 Spec 변경 \
   Chrome 하위 버전인 57 / 58 버전으로 낮추면 위 기능 지원 가능 \
   \*향후 나올 63버전에서는 https 지원 ( 해당 버전에서 확인후 공지 예정 ) \
   Chrome 버전 58 \~ 62

</details>

<details>

<summary><strong>MFO-MFJ 연계 설정 방법</strong></summary>

## 내용

1. 18년 5월 버전
   * 패치 파일 적용 및 설정 (pdf 파일 참조)
2. 18년 5월 이후 버전
   * 패치 필요 없음. (단, exem\_paltformjs.jar 상위 버전 사용)&#x20;
   * 설정 변경(2번\~5번)적용.

* 버전 확인 방법&#x20;
  * mfo pjs 내 exem-platformjs.jar 파일버전 경로 : \
    PlatformJS\_Home/svc/www/WEB-INF/lib
  * mfj pjs 내 exem-platformjs.jar 파일버전 경로 : \
    PlatformJS\_Home/svc/www/WEB-INF/lib
  * exem\_platformjs.jar 버전 체크방법 : \
    java -jar exem\_platformjs.jar -version



* 패치 파일 및 추가 문의사항은, 서비스 데스크에 연락주시기 바랍니다.

\#MFJ #Intermax #연계

***

### \[내용 관련 파일 첨부]

* [MFO-MFJ\_연계.pdf](https://gw.ex-em.com/api/works/applets/134/docs/17730/download/65138)

</details>

<details>

<summary><strong>MFC Oracle - DBMETRIC - Lock Session Count 수집 방식</strong></summary>

* <mark style="color:green;">**발생 고객사 : LX판토스**</mark>

### \[이슈 현상]

DBMETRIC - Lock Session Count와 Trend Analysis - WaitChain탭에서 보이는 세션 수와 다름

### \[이슈 원인]

수집방식이 다름. \
DBMETRIC - Lock session count : v$session에서 blocking session 값이 0이거나 null이 아닌 session을 카운트 WaitChain: v$wait\_chians에서 in\_wait=true인 session을 수집

### \[이슈 조치]

</details>

<details>

<summary><strong>MFC PostgreSQL SQL TEXT 수집(10분 주기) 시 실행 시간이 오래 걸리는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 신한은행**</mark>

### \[이슈 현상]

* MFC(PostgreSQL) SQL TEXT 수집(10분 주기) 시 실행 시간이 오래 걸리는 현상 (20초 이상)

### \[이슈 원인]

* SQL TEXT가 너무 길어서 네트워크 패킷 전송에 시간이 오래 걸리는 것으로 추측. \
  (Active Session에서 Client Write Event를 대기하는 것으로 나타남) \
  수집쿼리에서 SQL TEXT 관련 컬럼인 query 컬럼을 제외하면 속도가 3배 이상 빠른 것으로 확인

### \[이슈 조치]

* 현재 SQL TEXT를 중복으로 10분마다 수집하는 로직을 기존 수집되지 않은 SQL TEXT만 수집하도록 로직 개선 \
  조치내용 [패치 버전 링크 참고](https://app.clickup.com/t/25540965/MFC-3999) (이슈 코멘트에 QS 테스트 결과 첨부)

</details>

<details>

<summary><strong>LC재기동시 종료해야 하는 프로세스</strong></summary>

### \[이슈 현상]



### \[이슈 원인]

### \[이슈 조치]

* 종료해야 하는 프로세스 리스트
  1. LCO.exe
  2. LCS.exe
  3. LogCTRL.exe
  4. OLLOAD.exe
  5. planner.exe
  6. MaxGaugeCQ.exe
  7. LogViewer.exe
  8. LCS\_restart.exe

</details>

<details>

<summary><strong>MFS Express 버전 웹화면 지연현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 효성중공업**</mark>

## \[이슈 현상]

* 화면 로그인 및 웹화면 전체적으로 느리고 조회안됨

## \[이슈 원인]

* MSSQL express(무료)버전 사용으로 인한 수집DB 처리지연(express 버전은 리소스 제한: 1 core, 1GB mem, DB size 최대 10GB)&#x20;
  * 데이터 수집이 많은 상황에서 매우 한정된 자원으로 DB 인서트, 화면 조회 시 DB에서 데이터를 불러오는 작업이 지속적으로 발생하면서 처리지연 및 timeout 발생&#x20;
  * DB size 10GB 제한으로 인해 파티션DB가 수집주기보다 더 많이 생성됨&#x20;
  * 매일 새벽 DB lotate 수행하는 로직 처리지연으로 인해 DB가 제대로 삭제되지 않음

## \[이슈 조치]

* 미삭제 파티션 DB 수동삭제 및 보관주기 변경(기존 60days>30days)

</details>

<details>

<summary><strong>Config - Plan/Bind 수집 기능 off 설정 후 인스턴스 정보 변경 시 자동으로 On으로 변경되는 현상 발생</strong></summary>

## \[이슈 현상]

* Configuration ->Plan/Bind 수집 기능 off 설정 후 ->Instancne Management에서 인스턴스 정보 변경하여 저장 시 다시 Plan/Bind 수집 기능이 On으로 변경되는 현상

## \[이슈 조치]

*   Platform/sql/MFO\_Oracle or MFO\_PostgreSQL 폴더 내의 Config\_update\_db\_info53\_business.sql 파일 update 문 수정\
    (가장 마지막 줄 update 문에서 아래 내용과 같은 plan, bind, blocking session 3줄 제거 필요)

    <figure><img src="../.gitbook/assets/image (26).png" alt=""><figcaption></figcaption></figure>
* download\_sql\_plan = :dl\_plan,&#x20;
* download\_sql\_bind = :dl\_bind,&#x20;
*   download\_blocking\_session = :dl\_blocking


* 다음 패치 파일에는 해당 내용이 수정되어 포함 될 예정입니다.

</details>

<details>

<summary><strong>RTM>Session 관련 프레임 동작 이상</strong></summary>

* <mark style="color:green;">**발생 고객사 : HMC 투자증권,푸르덴셜**</mark>

## \[이슈 현상]

* RTM Active Session/Session Manager/Long Active Session Count/Lock Waiting Session Count 위 화면 에서 Session 데이터가 발생되지 못하여 비정상동작
  1. Active Sessions / Session Manager 프레임에서 데이터 표시 X
  2. Long Active / Lock Waiting Session Count 프레임에서 해당 인스턴스 누락

## \[이슈 원인]

* ACTIVE\_SESSION\_CNT 컬럼 null(NaN) 값 상태.

## \[이슈 조치]

* Configuration>Option>\[RTM] Server Active Count>\
  Active Session Count 값 정수 값 넣어준 뒤에 Save

</details>

<details>

<summary><strong>RTM>RAC View Bandwidth 변경하기</strong></summary>

## \[이슈 현상]

* Bandwidth 를 기본 값이 아닌 실제 사용 값에 맞춰 변경 (default 100)

## \[이슈 조치]

* apm\_web\_env 테이블의 BAND WIDTH 값 수동으로 Update&#x20;
* 예시
  * update apm\_web\_env set value=1000 where env\_key='BAND\_WIDTH';

</details>

<details>

<summary><strong>8월 Release 설치후 PA 에서 Data 조회 안되는 경우</strong></summary>

## \[이슈 현상]

* Partition Key 변경에 따른 쿼리 분기 오류

## \[이슈 조치]

* apm\_web\_env 테이블에 기준일 입력&#x20;
* 예시
  * insert into apm\_web\_env values (null null 'CHANGED\_PARTITION\_DATE' '2015-08-16' 0); ( PA에서 입력날 부터 New 파티션키 쿼리 적용 )

</details>

<details>

<summary><strong>Session/SQL 데이터 유실 현상 대응 방안</strong></summary>

* <mark style="color:green;">**발생 고객사 : 현대홈쇼핑,현대해상,건국대학교**</mark>

## \[이슈 현상]

1. 특정 인스턴스에서 SQL STAT 10min 서머리 안되는 현상 발생
2. Session 초단위 데이터 유실 현상

## \[이슈 원인]

* Data Gather에서 RTS와 연결이 끊어질때 socket 자원 반환을 하지 못함

## \[이슈 조치]

* 5.3.3\_170602.01(패치파일) or 1709 Release 교체 \
  링크 : [http://confu.ex-em.com/pages/viewpage.action?pageId=26083457](http://confu.ex-em.com/pages/viewpage.action?pageId=26083457)

</details>

<details>

<summary><strong>DB / RTS Daemon down 메시지 없어지지 않는 것에 대한 조치 방법</strong></summary>

## \[이슈 현상]

* RTM 접속 시 DB / RTS Daemon down 팝업 메시지가 사라지지 않음

## \[이슈 원인]

* Down이 발생 된 후에 정상적으로 돌아 왔음에도 불구하고 Boot 알람을 table에 Insert 못 해준 상태 (\*\* 재현경로가 불 특정하여 정확한 원인은 아직 파악이 안됨)

## \[이슈 조치]

1. ora\_alarm\_history 테이블에 Boot Alarm 데이터 insert 해준다. \
   (Down 알람이 발생 된 이후 시간으로.) \
   ex)insert into ora\_alarm\_history(partition\_key db\_id time type alert\_type name value lvl sms\_flag description) values('161028002' 2 '2016-10-28 13:53:58' 2 'SERVER ALERT' 'RTS Daemon Boot' 0 0 0 ''); \
   or \
   insert into ora\_alarm\_history(partition\_key db\_id time type alert\_type name value lvl sms\_flag description) values('161028002' 2 '2016-10-28 13:53:58' 2 'SERVER ALERT' 'DB Boot' 0 0 0 '');
2. ora\_server\_time 테이블에 위 1.번에 업데이터 한 시간으로 server\_alarm\_time을 업데이트 해준다. \
   ex) update ora\_server\_time set server\_alarm\_time='2016-10-28 13:53:58' \
   where server\_id=2
3. 크롬 재 접속 (\*\* Daemon -17.02.28.68 버전 이후 수정 됨. )

</details>

<details>

<summary><strong>Performance Trend View 성능 저하(PostgreSQL)패치</strong></summary>

* <mark style="color:green;">**발생 고객사 : 세틀뱅크,IMK**</mark>

## \[이슈 현상]

* Performance Trend View Session grid lock tree grid 실시간 진단 grid(조회 성능 저하)

## \[이슈 원인]

* ora\_session\_stat 에 ora\_session\_stat\_ix 인덱스를 생성 후 기존의 \
  ora\_session\_stat\_ux를 타지 않는 문제

## \[이슈 조치]

*   클릭 하는 시점의 partition\_key를 equal 조건으로 대입 하도록 수정 \
    파일 : MAXGAUGE\_181217.02.02.zip

    적용경로(파일위치) MAXGUAGE - PlatformJSsvcwwwMAXGAUGE \
    sql - PlatformJSsql

    \
    (PostgreSQL Repository) 링크 :\
    &#x20;[http://115.178.73.104:8080/pages/viewpage.action?pageId=33423655](http://115.178.73.104:8080/pages/viewpage.action?pageId=33423655)

</details>

<details>

<summary><strong>Chrome 호환성 문의(66.0.3359.117)관련</strong></summary>

* <mark style="color:green;">**발생 고객사 : 롯데면세점**</mark>

## \[이슈 현상]

* Chrome 업데이트 이후RTM화면 나오지 않음.

## \[이슈 원인]

* Chrome 차트에서 사용하는 canvas 사용방법 변경

## \[이슈 조치]

* PlatformJS 패치 필요. 패치 파일 필요시 S.D 에 연락 주시기 바랍니다.



\#Chrome #canvas #호환성 #RTM

</details>

<details>

<summary><strong>18년 10월 Release 설치 주의사항(DashBoard 설치 고객사)</strong></summary>

* <mark style="color:green;">**발생 고객사 현대해상**</mark>

## \[이슈 현상]

* 대시보드에서 MFO\_RTM 화면 연계되지 않음.

## \[이슈 원인]

* MFO 연계 방식 스펙 변경

## \[이슈 조치]

* 대시보드와 함께 사용하고 있는경우 서비스데스크팀으로 지원 요청. \
  추후 Release부터 하위 호환되도록 수정 예정.



\#DashBoard #대시보드&#x20;

담당자 : 김민서

</details>

<details>

<summary><strong>Trend Chart 에서 Legend 값이 갱신되지 않는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 대신증권**</mark>

## \[이슈 현상]

* Chrome탭 이동후 value 값이 갱신되지 않음.

## \[이슈 조치]

* maxgauge.zip 파일을 덮어 씌운다.
  * 적용경로 : PlatformJSsvcwwwMAXGAUGE
  * http://115.178.73.104:8080/pages/viewpage.action?pageId=27787269

</details>

<details>

<summary><strong>Chrome_32bit'앗이런'현상 조치 방법</strong></summary>

* <mark style="color:green;">**발생 고객사 : 한국금융증권,DB손해보험**</mark>

## \[이슈 현상]

* MFO모니터링중에Chrome'앗이런'현상발생 Chrome 32bit 환경에서발생

## \[이슈 원인]

* 메모리부족으로 인한 현상으로Chart처리 방식 개선

## \[이슈 조치]

* PlatformJS 패치 (platformjssvcwwwMAXGAUGERTM) \
  링크 : http://115.178.73.104:8080/pages/viewpage.action?pageId=33030331

</details>

<details>

<summary><strong>PA>Top-N Analysis 화면 하단 그리드에서 sql_text 출력 오류</strong></summary>

* <mark style="color:green;">**발생 고객사 : SK하이닉스**</mark>

## \[이슈 현상]

* PA>Top-N Analysis 화면 하단 그리드에서 sql\_text 출력 오류 발생

## \[이슈 원인]

* TopNAnalysis 에 사용된 SQL 문제

## \[이슈 조치]

* PlatformJS에 sql 파일 교체 ( 서비스 데스크에 문의해 주세요. ) \
  혹은 PlatformJS/sql/MFO\_Oracle/MFOPA2\_TopNAnalysis\_bottom\_sql.sql \
  파일 열어서 마지막 where 조건에 a.seq=1 추가

</details>

<details>

<summary><strong>Trace On/Off 기능 안되는 문제</strong></summary>

* <mark style="color:green;">**발생 고객사 : 한섬**</mark>

## **\[**&#xC774;슈 현&#xC0C1;**]**

* PA>Session Detail>Trace On/Off 동작>Trace 파일 생성 안됨

## **\[**&#xC774;슈 원&#xC778;**]**

* Trace SQL 오류

## **\[**&#xC774;슈 조&#xCE58;**]**

*   SessionDetail.js 파일 패치(20년11월 기준) \
    :MAXGAUGE/RTM/Frame/SessionDetail.js

    \
    Trace SQL 수정 (5.3.1.220118.01버전 ) \
    상세: 레드마인 Bug #4324 \
    링크 : http://confluence.exem-oss.org/x/lB-2D



\#trace #session detail #bug

</details>

<details>

<summary><strong>View Blocking Session 비활성</strong></summary>

* <mark style="color:green;">**발생 고객사 : 동관삼성디스플레이**</mark>

## \[이슈 현상]

* DB 19c/18c 버전인 경우Active Session>Blocking Session비활성

## \[이슈 원인]

* DB 12c까지만 체크 로직 적용

## \[이슈 조치]

* Session Detail 화면에서는 연계 가능함. \
  5.3.3.220117.01 이후 버전에 적용 \
  상세: 레드마인 Bug #4355



\#Blocking Session #bug

</details>

<details>

<summary><strong>Configuration>SMS Management 등록 시 SMS Registartion 에 추가 안되는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 산업은행**</mark>

## \[이슈 현상]

* 버그로 인하여 sms\_alert\_list 테이블에 insert 안되는 현상

## \[이슈 원인]

* 버그

## \[이슈 조치]

*   임시조치 \
    sms 테이블에 insert 작업.

    \
    insert into sms\_alert\_list values (sms\_user\_seq, db\_id, alert\_type, alert\_resource\_name, 1, 1);<br>

    sms\_user\_seq : sms\_user\_info 에 있는 해당 sms group 에 설정된 sms\_user\_seq\
    db\_id : 설정하려는 서버\
    alert\_type : "Tibero Alert Log"\
    alert\_resource\_name : select alert\_resource\_name from apm\_alert\_server\_tag\_value where server\_id = 36 limit 1; 의 결과 값 (alert path)

    \
    \*insert 문은 sms group 에 포함된 sms user seq 만큼 반복

    \
    3월29일 개별 패치파일 배포 예정.



\#SMS #sms\_alert\_list #MFT

</details>

<details>

<summary><strong>PA>SQL List 검색 조건 동작 오류(버그)</strong></summary>

## \[이슈 현상]

* PA>SQL List>검색조건 동작 안됨. \
  ( CPU Time/Logical Reads/ Physical Reads )

## \[이슈 원인]

* 버그

## \[이슈 조치]

*   Release에 맞춰 아래 링크 파일 다운받아 적용 필요 \
    적용경로 :  MAXGUAGE - PlatformJSsvcwwwMAXGAUGE

    \
    [1805 Release ](http://115.178.73.104:8080/pages/viewpage.action?pageId=34013451)\
    [1810 Release](https://app.gitbook.com/s/nizISEHGu9Pa4ey1VTgb/)&#x20;

    [1904 Release](https://app.gitbook.com/s/nizISEHGu9Pa4ey1VTgb/)&#x20;

\#SQLList #BUG #PA

</details>

<details>

<summary><strong>PA>Report Configuration 에서 new temeplate 생성 시 리스트에 보여지지 않는 현상</strong></summary>

* <mark style="color:green;">발생 고객사 : 나이스디앤비,롯데글로벌로직스</mark>

## \[이슈 현상]

* PA>Report Configuration 에서 new temeplate 생성 시 리스트 화면에 보여지지 않는 현상

## \[이슈 원인]

1. apm\_code\_info apm\_code\_list 에 Report 관련 데이터가 없어서 발생
2. Data Gatherinstall 로 기존 리파지토리에서 패치할 경우 Insert 가 누락됨 \
   (개발팀에 수정요청 상태)

## \[이슈 조치]

*   report 관련 데이터 apm\_code\_info 와 apm\_code\_list 에 Insert 진행 \
    (쿼리문은 아래 링크 참고)

    링크 : [https://publicdoc.clickup.com/25540965/p/h/rbeb5-687503/490df2c474604c7](https://publicdoc.clickup.com/25540965/p/h/rbeb5-687503/490df2c474604c7)



\#ReportConfiguration #new\_template #template생성 #report

</details>

<details>

<summary><strong>PA>PQ Tree 이상 현상 조치 방법</strong></summary>

* <mark style="color:green;">**발생 고객사 : 산업은행**</mark>

## \[이슈 현상]

* PA>PQ Session이 아님에도 불구하고 PQ Tree에 보여짐.

## \[이슈 원인]

*   MFOPA2\_PT\_trendSrc\_Mid\_PQTree.sql 쿼리 수정

    1. EXEM>Platformjs>SQL..경로.
    2. and d.pq\_inst\_id <>65532 부분을
    3. and d.pq\_inst\_id <>32767 로 변경.

    19년 3월 이후 버전 부터 수정되어 배포.

## \[이슈 조치]



\#pq #pq\_tree

</details>

<details>

<summary><strong>SQL Elapsed Time 화면에 점 데이터가 보이지 않는경우</strong></summary>

## \[이슈 현상]

* Elapsed Time(1초)이상의 SQL 이 종료 되었지만 점이 표시되지 않음.

## \[이슈 원인]

* 모니터링 중인 Instance 간의 시간 간격 차이.

## \[이슈 조치]

*   SQL Elapsed Time Frame 은 등록 된 Instance 의 Server Time 중 가장 빠른 시간을 기준으로 3분간의 데이터를 보여준다. \
    예시 : A인스턴스의 Server Time 10:05:00 / B인스턴스의 Server Time 10:03:00 인 경우

    1. SQL Elapsed Time Frame 은 Server Time이 더 빠른 A인스턴스의 Time (10:05:00) 이 기준이 된다.
    2. B 인스턴스에서 10:01:00 에 종료 된 SQL 은 SQL Elapsed Time Frame 에서 보여줄 수 있는 3분 데이터의 범위 (10:02:00 \~ 10:05:00) 를 벗어나므로 점으로 보여지지 않는다.
    3. B인스턴스에서 10:02:30 에 종료된 SQL 은 SQL Elapsed Time Frame 에서 보여줄 수 있는 3분 데이터의 범위 (10:02:00 \~ 10:05:00) 에 포함되므로 점으로 보여진다.

    제품 RTM의 Time 기준은, 선택 된 Instance 중 가장 빠른 시간 기준임.



\#Elapsed #Xview #dot #점 #time

</details>
