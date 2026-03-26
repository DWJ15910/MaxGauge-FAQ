# DataGather

<details>

<summary><strong>24.07 버전에서 stat_interval/send_stat_interval 옵션 기본 값 외에 다른 값 설정 시 1분 서머리 데이터 잘못 계산되어 보여지는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 삼성SDS**</mark>

## \[이슈 현상]

*   rts.conf > stat\_interval, snd\_stat\_interval 옵션을 기본 값 1sec 외에 다른 값 \
    (예시 : 1sec > 10sec) 으로 변경할 경우 db stat, db wait의 1분 서머리 데이터가 기본 값 설정 결과 대비 약 10배의 수치로 출력 되는 현상.

    <figure><img src="../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

## \[이슈 원인]

* 과거 SDS의 특정 환경에서 네트워크 패킷량 제한으로 인해 수집 주기 설정 변경이 되면서 \
  DB Stat, DB Wait 에 대한 1분 단위 요약 데이터 및 Delta 계산 처리에 대한 로직 수정 내용이 반영 되었는데 \
  24년 7월 최신 버전 업그레이드 시, 해당 내용이 반영 되지 않은 상태에서 수집 주기가 변동(1sec > 10sec) 된 데이터를 처리하면서 1분 서머리 데이터가 잘못 계산되는 문제.

## \[이슈 조치]

rts.conf > stat\_interval, snd\_stat\_interval 옵션 변경 없이 기본 값 1sec 로 설정하여 사용

* **향후 조치** \
  해당 옵션을 기본 값 1sec 가 아닌 다른 값으로 설정하여도 db stat, db wait의 1분 서머리 데이터가 정상 계산되도록 DG 수정 후, 재 공지 예정

***

◆ 관련 URL ◆

* [https://app.clickup.com/t/86eqv8tm5](https://app.clickup.com/t/86eqv8tm5)

</details>

<details>

<summary><strong>24년도 7월 버전부터 Slave DG의 Target DB Connection 생성 방식이 '직접 할당 → 커넥션 풀 사용' 으로 변경됨</strong></summary>

* <mark style="color:green;">발생 고객사 : EXEM</mark>

## 내용

* 24년도 7월 버전부터 Slave DG가 Target DB로 쿼리할 때 사용하는 DB Connecton 생성 방식이 직접 할당(=필요할 때마다 생성) → 커넥션 풀 사용(=DB 커넥션풀, 기본값 : 1)로 변경됐기 때문에 고객사 상황에 맞게 관련 히든 옵션 값을 적절하게 설정해야 함

### **\[**&#x54;arget DB 커넥션 풀 관련 히든 옵션 설정 방법 **]**

* 설정 위치 : Slave DGServer.xml의 \<ConnectionPool>영역에 추가
* 히든 옵션 별 설명
  1. \<target\_connection\_pool\_max\_size>1\</target\_connection\_pool\_max\_size> \
     : Target DB에 최대로 맺을 수 있는 커넥션 수 (기본값 : 1)
  2. \<target\_connection\_pool\_idle\_timeout>10\</target\_connection\_pool\_idle\_timeout> \
     : Target DB에 맺어둔 DB 커넥션이 해당 시간동안 Idle로 유지될 경우, 해당 커넥션을 Timeout으로 해제 (기본값 : 10분)
  3. \<target\_connection\_pool\_remove\_time>15\</target\_connection\_pool\_remove\_time> \
     : Target 커넥션 풀의 커넥션 개수가 해당 시간동안 0개로 유지될 경우, 해당 커넥션풀 자체를 제거 (기본값 : 15분)
  4. \<target\_query\_time\_out>60\</target\_query\_time\_out> \
     : 데이터 수집/조회를 위해 Target DB로 날아가는 모든 쿼리에 적용되는 Timeout \
     (기본값 : 60초)

### **\[**&#x54;arget DB 커넥션 풀 관련 히든 옵션 설정 시 주의 사항 **]**



1. DGServer.xml에 설정하는 옵션이므로, Slave DG를 재기동 해야만 반영됨
2. 해당 Slave DG가 모니터링 하는 모든 Target DB 별로 일괄 적용됨\
   (Target DB 별로 개별 설정 불가)
3. Slave DG가 Target DB로 쿼리하는 모든 작업들이 해당 커넥션 풀에서 DB 커넥션을 할당 받게 되므로, 동시에 수행될만한 작업 개수에 맞게 \<target\_connection\_pool\_max\_size> 를 적당한 값으로 늘려줘야 함
   * 예시 : Tablespace/Plan/Bind/Parameter/Blocking Session 수집을 켜둔 상황에, Tablespace Alert 까지 등록했다면 \<target\_connection\_pool\_max\_size>는 최대 6으로 설정해야 함
4. 만약 \<target\_connection\_pool\_max\_size>를 10으로 설정했더라도,\
   Target DB 커넥션은 초기에는 1개만 생성되며 필요할 때마다 순차적으로 늘어나기 때문에 Target DB 성능에 따라 커넥션이 실제로 max 까지 늘어나는 경우는 거의 없음

***

### \[내용 관리 파일 첨부]

[\[MFO\] Target DB 커넥션 풀 관리 기능 추가.pptx](https://gw.ex-em.com/api/works/applets/134/docs/29467/download/136544)

</details>

<details>

<summary><strong>24.07버전 Temp Session 수집 기능 사용시 Target DB에 view 생성 및 권한 부여 필수안내</strong></summary>

* <mark style="color:green;">**발생 고객사 : EXEM**</mark>

## 내용

* 24/07 버전 부터 temp session 수집 기능 추가
* Maxgauge 화면 Configuration > Repository Configuration > Logging Setting 에서 'Temp' 항목 활성화 시 수집 가능
*   해당 기능을 사용하는 경우 수집이 필요한 모든 Target DB를 대상으로 아래 스크립트 실행이 필요

    * sys계정으로 진행

    \==========================================

    1.view 생성 \
    SYS > create or replace view xm$ktsso as select \* from x$ktsso; \
    2.권한 부여 \
    SYS > grant select on xm$ktsso to maxgauge

&#x20;      \===========================================

***

### \[내용 관련 파일 첨부]

*

    <figure><img src="../.gitbook/assets/image (10).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary><strong>Master DG에서 &#x3C;compress_parallel> 옵션을 true로 사용 시 주의 사항</strong></summary>

* <mark style="color:green;">**발생 고객사 : 건강보험공단**</mark>

## \[이슈 현상]

* Partition Compress 작업 수행 시 compress\_parallel\_count 만큼 커넥션 풀을 사용하기 때문에, connection\_pool\_max\_size 가 compress\_parallel\_count 보다 작거나 같으면 \
  새벽 3시에 Partition Compress 진행 시 다른 주요 작업들(=중앙 라이선스 체크, REPO Select 등)이 정상적으로 수행될 수 없음

## \[이슈 원인]

* Partition Compress 시 BASE\_CONNECTION\_POOL을 Max 까지 사용하면서 문제 발생

## \[이슈 조치]

* Master DG에서 \<compress\_parallel> 옵션을 true로 사용할 경우, \<connection\_pool\_max\_size> 를 \<compress\_parallel\_count> 보다 크게 설정해줘야 함
  * 예시 : compress\_parallel\_count 보다 connection\_pool\_max\_size를 +5 혹은 +10 해줘야 함

</details>

<details>

<summary><strong>AIX 수집 서버 중앙라이선스 등록 불가</strong></summary>

* <mark style="color:green;">**발생 고객사 : 국민연금공단**</mark>

## \[이슈 현상]

*   중앙라이선스 버전(=2308R, 2311R) 수집 서버를 AIX 서버에 구성할 경우 라이선스 등록 불가

    <figure><img src="../.gitbook/assets/image (15).png" alt=""><figcaption></figcaption></figure>

## \[이슈 원인]

* AIX 서버에서 라이선스 암/복호화 관련 라이브러리 정상 동작 불가

## \[이슈 조치]

* 임시로 라이선스 체크 없이 모두 TERM LICENSE VALID로 처리되도록 수정

※ 추후 AIX 수집 서버에서도 중앙 라이선스 로직이 정상 동작할 수 있는 버전으로 별도 배포 예정

</details>

<details>

<summary><strong>PA에서 데이터 튀는 현상 발생시 조치 가이드</strong></summary>

## 내용

* sysstat\_abnormal\_increase\_factor 파라메터 변경. \
  이전 값 과 비교하여 크게 상승시 해당 구간(sec)데이터 삭제. \
  ( 이전값 X (설정)값 < 튄 값 인 경우에 보정 )&#x20;
* 예시 : 설정값 \<sysstat\_ab..>300\<sysstat\_ab..> \
  예를들어 데이터가 10씩 들어오는 경우, 10 X 300 = 3000 \
  '3000' 이상의 값은 모두 보정 대상.

</details>

<details>

<summary><strong>SMS TEST 사용법 가이드</strong></summary>

* <mark style="color:green;">**발생 고객사 : 삼성전기**</mark>

## 내용

* SMS TEST 수행 시 에러 발생 \
  Error : could not found or load main class com.exem.mfo.service.sms.XmAlarmMGR
  * Data Gather의 OS 환경에 맞는 classpath 구분자 사용 \
    Linux 일 경우 : (콜론), Windows 일 경우 ; (세미콜론)&#x20;
  * 예시 :
    1. Linux : java -classpath "./sample\_sms.jar:./ojdbc6.jar:./ojdbc5.jar" com.exem.mfo.service.sms.XmAlarmMGR test
    2. Windows : java -classpath "./sample\_sms.jar;./ojdbc6.jar;./ojdbc5.jar" com.exem.mfo.service.sms.XmAlarmMGR test
* 담당자 : 권순형

</details>

<details>

<summary><strong>Slave log 에서 Plan/Bind 수집 로그 해석 방법</strong></summary>

## 내용

* **Slave log 에서 Plan/Bind 수집 로그 해석 방법**\
  \[MGR SQL PLAN/BIND]
  * Total SQL Count=62, Added SQL Count=2, Filter SQL Count=60 ( DB\_ID=1 ) : 전체 SQL\_ID 수 / 수집 대상 SQL\_ID 수 / 필터링 된 SQL\_ID 수
  * Get Row Count=44, Sql Exec Count=2(in:1), Elaped=86ms ( DB\_ID=1 ) : 수집 Row 수 / 수집쿼리 수행 수 (IN 조건) / 수집 소요 시간
  * Log Row Count=3, Dupkey Count=41, Elapse=6ms ( DB\_ID=1 ) : 입력 Row 수 / 중복 제거 된 Row 수 / 입력 소요 시간

</details>

<details>

<summary><strong>Slave Gather 추가하는 방법</strong></summary>

## 내용

* **Slave Gather 추가하는 방법**
  * Windows
    * Data GatherServer\_S1 폴더를 복사한다.
    * 실행파일 이름을 변경한다.
    * DGServer.xml 파일 수정한다.
    * 서비스를 등록한다.
    * (RTS Daemon) rts.conf 에서 Data Gather port를 수정한다.
    * Data GatherServer\_M 의 DGServer.xml 파일을 수정한다.
    * Master Gather 서비스 재기동.
    * common.conf 를 수정한다.
    * mxg\_obsd\_service\_install.bat 수정한다. 10.Observer 등록한다.
  * Linux
    * Data GatherServer\_S1 디렉토리를 복사한다.
    * .mxgrc 파일 수정한다.
    * DGServer.xml 파일 수정한다.
    * common\_linux.conf 파일 수정한다.
    * 실행파일 이름 변경한다.
    * Data GatherServer\_M 의 DGServer.xml 파일을 수정한다.
    * (RTS Daemon) rts.conf 에서 Data Gather port를 수정한다.
    * Master Gather 재기동한다.
    * Slave Gather Start.
    * 프로세스 확인 추후 Slave 추가 방법 쉽게 개선 예정

\#Data Gather #Slave #Data Gather #Slave 추가 #Slave Gather 추가

***

### \[내용 관련 파일 첨부]

[\[FAQ-109\]DG Slave 추가하기\_20170721\_v5.docx](https://gw.ex-em.com/api/works/applets/134/docs/17765/download/65114)

</details>

<details>

<summary><strong>8월 Release 패치후 당일 날짜 Migration (날짜 기준 파티션) 방법</strong></summary>

## 내용

* MFO 5.3.1 ->5.3.2 패치시, \
  java -jar MFO532\_Migration.jar 실행시, 당일 데이터가 Migration 됨. \
  (파일 위치 : EXEMDGServer\_Mbin)

</details>

<details>

<summary><strong>target_connect_retry 사용 방법</strong></summary>

## 내용

* Maxgauge 패스워드 입력 오류에 및 변경 상황에 따른 장애 대책
  * DGServer.xml 내 target\_connect\_retry 옵션(Default:10)
  * 설정값 이상으로 오류 발생시 JDBC Connection 동작 멈춤
  * target\_connect\_retry \_New Feature 문서 참고

target\_connect\_retry #jdbc #Library Cache Lock #ORA-01017

***

### \[내용 관련 파일 첨부]

* [\[170517\]\_\[target\_connect\_retry 옵션 추가\]\_\[New Feature\].pptx](https://gw.ex-em.com/api/works/applets/134/docs/17756/download/65094)

</details>

<details>

<summary><strong>dg.act에 대한 obsd 정상 동작 여부 확인방법</strong></summary>

## 내용

* dg.act에 대한 obsd 정상 동작 여부 확인
  1. **dg.act 파일의 쓰기권한을 제거한다.**
  2. **common.conf의 obs1\_activity\_time 값을 5초로 설정 후 obsd를 재기동한다.**
  3. **observer를 debug 모드로 수행하여 activity check**&#x20;
     * (Windows)&#x20;
       * E:EXEMData GatherSever\_S1binmxg\_obsd.exe -f “E:EXEMData GatherSever\_S1confData Gathercommon.conf” -i 10 -OTHERD -H “E:EXEMData GatherSever\_S1"&#x20;
     * (Linux)&#x20;
       * /home/maxgauge/MXG\_532/mxg\_obsd -f /home/maxgauge/MXG\_532/Data GatherServer\_S1/conf/Data Gather/common.conf -i 10 -OTHERD -d
  4. Data Gather log / obsd log / observer debug 화면을 확인한다.&#x20;
* **obsd 정상동작 시 아래와 같은 재기동 메세지가 Data Gather log에 반복적으로 기록됨**

```
[15:46:49.195] [INFO ] -------------------------------------------------------------
[15:46:49.202] [INFO ] Data Gather for MaxGauge Slave Started.
[15:46:49.203] [INFO ] [System Environment]=========================================
[15:46:49.203] [INFO ] Java Vendor    : Oracle Corporation
[15:46:49.204] [INFO ] Java Version   : 1.8.0_144
[15:46:49.204] [INFO ] Java Home      : C:Program FilesJavajre1.8.0_144
[15:46:49.205] [INFO ] Java ClassPath : F:EXEMData GatherServer_S1binData GatherServer_S1_x86_64.exe;
[15:46:49.205] [INFO ] =============================================================

```

* **obsd 정상동작 시 아래와 같은 재기동 메세지가 obsd log에 반복적으로 기록됨**

{% code overflow="wrap" %}
```
[check_Daemon] restart Daemon.
[15:46:50][observer]check_Daemon(): restart otherd(1) after kill
[check_Daemon]start Daemon.
[15:47:00][observer]check_Daemon(): restart otherd(1)
[check_Daemon]cpu : 0.000704
[check_Daemon]otherd active 1270(limit:5).
kill reason: 4.  value: 1270
[15:47:20][observer]check_Daemon(): kill otherd(1). (rtad activity): otherd active 1270(limit:5).
```
{% endcode %}

</details>

<details>

<summary><strong>DB Warning 알람 체크 방식 및 Data Gather Slave Hang 정보 공유합니다.</strong></summary>

## 내용

DB Warning 알람 체크 방식

* Latch Wait Session Count(sec) : 초당 세션 데이터 중 \
  ‘latch%’ 이벤트들의 카운트로 알람 체크
* Library Cache Pin/Lock Wait Duration(sec) : 초당 세션 데이터 중 library cache lock library cache pin 이벤트의 SECOND\_IN\_WAIT 값으로 wc이상 알람 체크
* Lock Wait Duration(sec) : 초당 세션 데이터 중 ‘enq%’ 이벤트들의 SECOND\_IN\_WAIT 값으로 wc이상 LOCK\_WAIT\_TIME 알람 체크
* Data Gather Slave Hang 발생 원인 및 개선 방향 Data Gather Slave의 스케쥴 작업들을 담당하는 Manager Thread 하나가 존재.



* Manager Thread 역할&#x20;
  * 1분 주기 : sms 스케쥴 정보 체크 및 리로딩&#x20;
  * 서버 상태 알람 정보 체크 및 리로딩&#x20;
  * 인스턴스의 단위 정보 체크 및 리로딩&#x20;
  * 슬레이브의 서버 상태 저장 dg.act 파일 수정시간 변경(옵저버가 체크에 이용함)
  * Slave 로깅 처리 상황 로그 파일에 기록
  * 메모리에 기억하고 있는 sql\_list가 200000건 이상일 경우 \
    사용되지 않고 있는 sql\_id 제거\
    \
    하루 주기 : tnsname 정보 리로딩 \
    하루 동안 보관된 sql\_list( sql\_id 보관 sql\_text 요청 용도 ) Clear



* Manager Thread Hang으로 인하여 발생할 수 있는 문제로는 \
  주기적으로 체크하는 정보 갱신 불가능 sql\_text 누락 로그파일 변경 실패가 발생할 수 있으며 현재는 Observer 를 이용하여 Hang 상태를 감지하여 재기동하는 방법으로 해결책을 제시하고 있으나 근본적인 원인이 해결이 필요합니다.

리파지토리 부하 상황 또는 Lock경합 발생시 정보를 주기적으로 로딩하는 부분에서 Hang 상태 발생될 가능성이 보이고 또 담당하는 Thread는 게더가 구동될 때 단 한번만 실행되는 Thread로써 자체적으로 Hang 체크 Manager Thread를 다시 실행시켜주는 기능이 없습니다.

* Data Gather 패치로 해당 내용을 개선할 예정에 있으며 \
  Query Timeout 적용 Thread 상태 자체적으로 체크(재실행) sql\_list 관리 기능 분리\
  (로깅에 영향을 줄 수 있음으로 분리한다) \
  위 내용이 적용될 예정입니다.



* 알람중 DB Warning에 대한 내용 설명 및 Manager Thread Hang으로 인해 자주 사용되는 SQL Text가 누락될 수 있는 사항에 대한 설명입니다. 업무에 참고하세요.

</details>

<details>

<summary><strong>stat(sigma)초당로깅 방법</strong></summary>

* <mark style="color:green;">**발생 고객사 : 네이버, 한국캐피탈**</mark>

## 내용

* DB STAT OS STAT Sigma 값 저장 방법.&#x20;
  1. Stat id 확인
  2. Sec\_logging\_json 파일 작성.&#x20;
  3. {Data Gather\_HOME}디렉토리에 sec\_logging.json 파일 복사&#x20;
  4. Data Gather\_M Install(테이블 생성) ora\_db\_stat\_temp\_partitionkey apm\_db\_os\_stat\_temp\_partitionkey&#x20;
  5. Slave Data Gather 재기동. \
     \*로깅 중지 방법 (sec\_logging\_json) 파일 삭제

</details>

<details>

<summary><strong>Data Gather 서비스 jdk 경로 변경하는 방법</strong></summary>

## 내용

* Data Gather 가 connection pool 방식 변경으로 인하여, JAVA 1.8 ver 이상을 사용하도록 변경됨에 따라 기존 1.7 ver 이하 버전에서 사용 중인 고객사 패치 시 장애 대책&#x20;
* Data Gather 서비스 기동 시, PlatformJS내에 내장하여 사용 중인 jdk 1.8 경로 지정하여 실행 Data Gather 서비스 jdk경로 변경.doc 문서 참고



\#Data Gather #jdk #JAVA\_HOME

***

### \[내용 관련 파일 첨부]

* [\[FAQ-106\]D.G 서비스 jdk경로 변경\_20181030\_v1.docx](https://gw.ex-em.com/api/works/applets/134/docs/17749/download/65113)&#x20;

</details>

<details>

<summary><strong>18년 10월 Release 설치 주의사항(Data Gather SND)</strong></summary>

## 내용

* 10월 Release 패치시 Data Gather\_S 기동시, CPU 과점유 현상.(CPU 100%) 문제 발생&#x20;
* 10월 Release과, 이전버전의 호환성 차이로 인해 현상 발생&#x20;
* 예시
  * RTS(Ver.180627)+Data Gather(Ver.181008)조합 - (호환성 보장 X)\
    설치 완료후, Data Gather 기동전에 Daemon 과 Data Gather 의 (SND)파일 제거. \
    추후 각 모듈간의 호환성이 없어도,심각한 장애 상황이 발생하지 않도록 개선 예정

\#Data Gather #SND #SNDF #CPU

</details>

<details>

<summary><strong>Data Gather Connection pool 파라메터</strong></summary>

## 내용

1. 파라메터의 의미
2. Connection pool 개수/설명 \*DGServer.xml 에 있는 connection pool 설명 자료 입니다. 참고 하시기 바랍니다. (추후 적정 설정 값 및 설정 방법에 대한 개선이 진행될 예정입니다. )

***

### \[내용 관련 파일 첨부]

* [connection\_pool 설정 가이드.pptx](https://gw.ex-em.com/api/works/applets/134/docs/17737/download/65126)

</details>

<details>

<summary><strong>Network 패킷 사이즈 가이드</strong></summary>

## 내용

1. 네트워크 트레픽 사용량 제한 환경 활용 목적
2. RTS ->Data Gather 패킷 사이즈 측정치
3. 패킷 사이즈 조절(설정)방법(rts.conf)

***

### \[내용 관련 파일 첨부]

* [DG\_Network\_packet\_size.pptx](https://gw.ex-em.com/api/works/applets/134/docs/17736/download/65133)

</details>

<details>

<summary><strong>17년 9월 Release 패치시 주의사항</strong></summary>

## 내용

1. Public영역에 있는 데이터를 인스턴스 레벨로 이관(PostgreSQL Repository)
2. non partition 테이블을 partition table로 변경(Oracle Repository)&#x20;
   * 2-1. java -jar Data GatherServer.jar install 명령 실행&#x20;
   * 2-2. Master Data Gather 실행&#x20;
   * 2-3. Repository DB Type에 따라 public\_to\_partition\_migration.sql 실행



상세 : TBS/parameter이관문서 참고(스크립트 파일 포함)

***

### \[내용 관련 파일 첨부]

* [TBS\_parameter 이관\_스크립트.docx](https://gw.ex-em.com/api/works/applets/134/docs/17735/download/65145)

</details>

<details>

<summary><strong>wait_class명에 'Queueing'누락</strong></summary>

## \[이슈 현상]

* ora\_wait\_event에 wait\_class\_no가 12인경우 wait\_class명을 넣어주지않음

## \[이슈 원인]

* wait\_class\_no가 12인 경우 Queueing 으로 문자열 삽입하도록 변경

## \[이슈 조치]

*   패치 유/무와 상관없이 아래 내역 수행.

    <figure><img src="../.gitbook/assets/image (21).png" alt=""><figcaption></figcaption></figure>

    1. 기존 인스턴스들에 대해서 Repository DB에 직접 update 쿼리 수행 \
       Oracle Repository : update ora\_event\_name set wait\_class = 'Queueing' where wait\_class#=12 and wait\_class is null; \
       PostgreSQL Repository : update ora\_event\_name set wait\_class = 'Queueing' where wait\_class\_no=12 and wait\_class is null;
    2. 2008 버전 패치파일 적용. Data Gather for MaxGauge5.3.3\_201103.01 \
       (해당 패치를 사용하더라고 1번 내용 수행 해야 함.)

</details>

<details>

<summary><strong>action 조회 시 null값만 조회되는 현상</strong></summary>

## \[이슈 현상]

* PA>Top-N Analysis action탭 조회 시 null값만 조회되는 현

## \[이슈 원인]

* top\_sql\_stat\_1hour 테이블의 action 데이터 수집되지 않음

## \[이슈 조치]

* 파라메터 설정을 통한 action 데이터 수집 활성화
  1. Slave Gather의 DGServer.xml 수정 \
     AdditionalOptions 하위에 top\_n\_include\_action=true 추가 (hidden option)
  2. Slave Gather 재기동하여 적용

</details>

<details>

<summary><strong>Data Gather 설치 폴더 내에 디버그 로그가 계속해서 쌓이고 있음</strong></summary>

### \[이슈 현상]

* Data Gather 설치폴더bin 내에 Data GatherServer\_S1\_x86\_64.exe.stderr.log 라는 \
  디버그 Log 파일이 계속 쌓이고 있음

### \[이슈 원인]

* java.exe 빌드 프로그램이 버전 업 되면서 redirect를 기본적으로 사용하는 것으로 변경되어 문제가 발생

### \[이슈 조치]

*   운영하고 있는 Data Gather 비트와 동일한 Data GatherSever\_XX\_x86(\_64).config 파일에 Stderr NUL 옵션을 추가하면 해당 파일을 생성하지 않음 (설정방법.png 참조) \
    ( Mastger Slave 모두 발생 중이며 파일 내용 변경 후 Data Gather 재기동 해야 반영 됩니다. )

    <div align="left"><figure><img src="../.gitbook/assets/image (24).png" alt=""><figcaption></figcaption></figure></div>

</details>

<details>

<summary><strong>Data Gather 에서 session 서머리 안되는 이슈</strong></summary>

* <mark style="color:green;">**발생 고객사 : 현대경제연구원,한화S\&C**</mark>

## \[이슈 현상]

* 게더에서 ora\_session\_stat\_daily 시 에러 메세지 발생하며 Summary 실패\
  \[SUMMARY RUNNABLE] Error : \
  PSQLException:ERROR: bigint out of range where: SQL statement\
  ... 생략

## \[이슈 원인]

* session 데이터들 중에 logical\_reads 혹은 physical\_reads 값이 \
  음수로 튄 큰 값이 들어가서 summary 시 오버플로우 발생

## \[이슈 조치]

* 값이 튀었던 구간 확인하여 update 및 수동으로 summary 수행
  1. 해당 구간 value 값 확인. \
     select s.partition\_key\
     s.db\_id\
     s.sid \
     s.logon\_time \
     s.physical\_reads \
     from cylearnw.ora\_session\_stat s \
     where s.partition\_key>= '190504003' \
     and s.db\_id = 3\
     and

</details>

<details>

<summary><strong>TBS/Disk/ora_alert Alert(SMS)설정주의사항</strong></summary>

## \[이슈 현상]

* TBS/Disk Usage 내용 SMS 테이블에 제대로 보여지지않음

## \[이슈 조치]

1. p$value 이 아닌 p$description 파라메터 사용.
2. Alert Tag 적용 필요. \
   sms\_alert\_tag\_사용방법.txt(참고)

***

### \[이슈 조치 파일 첨부]

* &#x20;[sms\_alert\_tag\_사용방법.txt](https://gw.ex-em.com/api/works/applets/134/docs/17707/download/65144)

</details>

<details>

<summary><strong>네트워크 불안정시 계속적인 RTS Daemon Disconnect Alert 발생</strong></summary>

## \[이슈 현상]

* 네트워크 불안정시 계속적인 RTS Daemon Disconnect Alert 발생

## \[이슈 원인]

* RTS Data Gather간 네트워크 에러가 발생할때마다 Disconnect Alert 발생

## \[이슈 조치]

* rts\_Daemon\_disconnect\_repeat\_count 파라메터를 통한 제어&#x20;
* 예시
  1. rts\_Daemon\_disconnect\_repeat\_count = 0 : \
     Daemon connect/disconnect알람/로깅/화면 모두 받지 않음.
  2. rts\_Daemon\_disconnect\_repeat\_count = 1 : 계속 받음 (Default)
  3. rts\_Daemon\_disconnect\_repeat\_count>1 : 설정 횟수 만큼 반복시 알람/로깅/화면 받음

</details>

<details>

<summary><strong>Data Gather_S 옵져버 로그에 불필요한 메시지 기록됨</strong></summary>

## \[이슈 현상]

* common.conf 파일 내 (obs1\_keyword2 입력값 오류)

## \[이슈 조치]

* obs1\_keyword2=Data GatherServer\_S1\_x86\_64\_ \
  맨 뒤의 \_ 제거 후 obsd 서비스 재기동. \
  http://115.178.73.20:32798/issues/4293 -obsd 는 common.conf 내의 keyword 로 Data Gather process 의 생사를 감지하는데 Data GatherServer\_S1\_x86\_64\_ Process를 체크하여 발생하는 현상.

</details>

<details>

<summary><strong>Data Gather에서 12c 환경과 jdbc 연결 시 ora-28040 ... 에러 조치</strong> <strong>방법</strong></summary>

* <mark style="color:green;">**발생 고객사 : 롯데손해보험**</mark>

## \[**이슈 현상]**

* Data Gather가 12c 환경과 jdbc 연결 시 ora-28040 no matching authentication protocol 에러 (\*\* 무조건 발생 되지는 않으며 사이트 환경에 따라 정상동작 됨)
  1. Oracle Repo 환경이 12c 환경인 경우 (Logging 불가)
  2. Target 인스턴스 DB가 12c 환경인 경우 (jdbc 연결로 수집되는 data 누락)

## \[**이슈 원인]**

* 17년 9월 Release까지는 Data Gather에서 ojdbc5.jar 로 빌드.

## \[**이슈 조치]**

* Data GatherServer\_M & Data GatherServer\_S1librepo.jar 파일을 ojdbc6.jar 교체 \
  ex) ojdbc6.jar 파일을 repo.jar으로 rename 하여 교체 \
  (\*\* 최신 Release에서는 기본으로 ojdbc6.jar로 빌드 됨)

</details>

<details>

<summary><strong>MFT RTM-RTS Daemon Disconnect 알람 미삭제 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 롯데글로벌로지스**</mark>

## \[이슈 현상]

*   RTM 화면에서 RTS Daemon disconnect 알람 미삭제

    <figure><img src="../.gitbook/assets/image (27).png" alt=""><figcaption></figcaption></figure>

## \[이슈 원인]

* 5일전 발생한 RTS Daemon disconnect 알람 발생 이후 연결이 정상적으로 복구되었음에도 알람이 계속 발생
  * ora\_alarm\_history 및 alarm\_last\_info 테이블에 RTS Daemon connect / RTS Daemon disconnect 알람이 같은 초단위로 발생
  * 해당 버전에서는 같은 초 단위 이내의 alarm을 체크하는 쿼리에 문제가 있어 수정 요청
  * 추후 최신버전으로 패치 시 적용 예정

## \[이슈 조치]

* alarm\_last\_info 테이블의 데이터를 초 단위 차이나도록 수동으로 UPDATE 조치

</details>

<details>

<summary><strong>Slave Data Gather 의 network resource 가 CLOSE_WAIT 상태로 증가</strong></summary>

* <mark style="color:green;">**발생 고객사 : 현대홈쇼핑**</mark>

## \[이슈 현상]

* Slave Data Gather 가 사용하는 포트로 CLOSE\_WAIT 상태의 network resource가 증가

## \[이슈 원인]

* Data Gather에서 RTS와 연결이 끊어질때 socket 자원 반환을 하지 못함

## \[이슈 조치]

* 5.3.3\_170602.01(패치파일) or 9월 Release 교체 \
  http://confu.ex-em.com/pages/viewpage.action?pageId=26083457

</details>

<details>

<summary><strong>OBSD(Activity time)에 의해 Data Gather 재기동 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 KB캐피탈**</mark>

## **\[**&#xC774;슈 현&#xC0C1;**]**

* OBSD(Activity time)에 의해 Data Gather 재기동 현상

## **\[**&#xC774;슈 원&#xC778;**]**

* partition 생성시 dg.act 파일 갱신못하는 경우 \
  또는 Data Gather 재기동시, OBSD 의 dg.act 파일 체크 시점 오류로 인하여 발생

## **\[**&#xC774;슈 조&#xCE58;**]**

* 5.3.3\_170307.01 version으로 패치 필요. 해당 버전에서 수정됨. \
  (스펙변경 : Data Gather 재기동시, dg.act 파일 즉시 갱신하도록 수정.)

</details>

<details>

<summary><strong>17년 05월 Release 주의 사항</strong></summary>

## \[이슈 현상]

* TBS 알람 동작 안됨.( ora-00942 에러 발생 )

## \[이슈 원인]

* TBS 알람 체크 sql 수정으로 인한 문제 ( xm$ktfbfe xm$ktfbue 생성 필요. )

## \[이슈 조치]

1. run\_by\_sys.sql 파일에 추가 후 @run\_by\_sys.sql 실행하여 뷰 생성
2. sysdba 계정으로 접속하여 해당 구문을 실행하여 뷰 생성
   * execute immediate 'create or replace view xm$ktfbfe as select \* from x$ktfbfe'; execute immediate 'create or replace view xm$ktfbue as select \* from x$ktfbue';

**!!5월 Release을 설치&패치 진행 된 사이트에서는 무조건 해당 뷰를 생성 하여 주세요!!!**

</details>

<details>

<summary><strong>년도 변경 이후 partition_trigger 갱신 문제로 summary 가 정상 처리되지 않는 문제</strong></summary>

## \[이슈 현상]

* 파티션 트리거 갱신 문제로 partition\_key 에러 발생 및 서머리 비정상 작동

## \[이슈 조치]&#x20;

1. ora\_last\_summary 테이블 업데이트 \
   update ora\_last\_summary set sys\_10min\_summary\_time = '2018-01-01 00:00:00' update ora\_last\_summary set sys\_daily\_summary\_time = '2018-01-01 00:00:00' \
   update ora\_last\_summary set sql\_daily\_summary\_time = '2018-01-01 00:00:00'
2. Data Gather Slave 재기동
3. 수정 된 프로시져 반영을 위한 17년 1월 Release 이후 최신 버전으로 패치 가이드 \
   17년 1월에 공지 되었었으나, 구 버전을 계속해서 사용중인 사이트에서는 따로 조치가 필요함. \
   \
   ex) 대우조선해양, 네패스, 일산병원 등 ( 설치 버전 조사 엑셀 문서 참고 ) \
   Repository DB : PostgreSQL

</details>

<details>

<summary><strong>Data Gather가 서비스로 기동되지 않</strong>음</summary>

* <mark style="color:green;">**발생 고객사 : 동부생명,통계청**</mark>

## \[이슈 현상]

* Data Gather 가 서비스로 기동되지 않음 - Debug 모드로 메모리 옵션주고 시작하면 \
  Could not reserve enough space for object heap 에러 발생

## \[이슈 원인]

* JAVA 32bit 의 경우 최대 4GB까지만 지원 가능

## \[이슈 조치]

1. java만 32bit환경이라면 64bit로 교체 \
   \*\* java bit 확인 방법 \
   cmd 창에서 java -d64 -version 실행
2. OS도 32bit 환경이라면 Data Gather Master Slave 의 메모리를 최대한 낮춰서 서비스 실행

</details>

<details>

<summary><strong>SQL NET 자동 해지되는 현상</strong></summary>

## \[이슈 현상]

* SQL NET 자동 해지되는 현상

## \[이슈 원인]

1. 잘못 된 maxgauge user / password 입력으로 연결 시도 count가 초과되었을 경우
2. DB maxgauge User 의 password 가 locked / expired 되어 접속이 불가한 경우

## \[이슈 조치]

1. 잘못 된 maxgauge user / password 입력으로 연결 시도 count가 초과되었을 경우&#x20;
   1. 1-1. Slave log, ora\_alarm\_history table 조회하여 연결시도 count 초과 이력 확인.&#x20;
   2. Slave log : \[FLAG OFF] All target access flag turn off. \
      ora\_alarm\_history : select \* from tprod11wp.ora\_alarm\_history where name like '%Flag%'
   3. 1-2. Repository 에서 암호화 된 maxgauge user password 확인 \
      select \* from apm\_db\_info&#x20;
   4. 1-3. Data GatherServer\_S1bin 에서 2. 에서 확인 한 password 복호화하여 패스워드 입력 값 확인. \
      java -jar Data GatherServer.jar decrypt \
      input : \_r1+UR2au0uOIBigbc0Sf2cppeGgUdptcL1uDQuEs4J/PusdX1Fcr&#x20;
   5. 1-4. 3. 확인 결과 잘못 된 패스워드 입력되어 있다면, 올바른 패스워드로 수정. Configuration>Instance Management>DB Password 수정.
2. DB maxgauge User 의 password 가 locked / expired 되어 접속이 불가한 경우&#x20;
   1. 2-1. Target DB 접속&#x20;
   2. 2-2. user account status 확인 select username, account\_status, expiry\_date from dba\_users where username='MAXGAUGE';&#x20;
   3. 2-3. user account unlock alter user MAXGAUGE account unlock;

</details>

<details>

<summary><strong>Disk Usage - ora_file_system_info 데이터 수집 문제</strong></summary>

## \[이슈 현상]

1. Disk Usage 알람 설정 시 Interval 마다 수집 되는 데 알람 설정 Delete 이후에도 계속 쌓이는 현상 ->ex) Interval : 5 ->5초마다 계속해서 쌓임
2. Disk Usage 데이터의 경우 Data Gather <->RTS 최초 연결 시 한번만 수집 됨. \
   ->보관 주기가 지난 후에 Disk Usage 알람 설정 시 List 출력되지 않음

## \[이슈 원인]

* ora\_file\_system\_info 데이터 수집 문제

## \[이슈 조치]

1. 알람 삭제 후 RTS Daemon 재기동 필요
2. Data Gather 재기동 시 다시 1번은 수집 하여 List 출력 \
   최신 18년 2월 Release 에 Data Gather 개선하여 반영 예정

</details>

<details>

<summary><strong>RTM SQL Text 가 누락되어 보여지는 현상</strong></summary>

## \[이슈 현상]

* RTM 에서 SQL TEXT가 누락되어 보여진다. \
  (session manager sql detail active session...등등)

## \[이슈 원인]

* SGA영역에서 SQL text 주소값 설정이 잘못되어 발생

## \[이슈 조치]

*   아래 방법으로 해당 주소값을 수동으로 재 설정


*   디버그 로그 실행시 숫자가 세개씩 6줄 나오는 부분이 있는데, 그중에 f: 의 값으로 조절한다. f: 0x0170(아래의 로그 참고)의 값을 십진수로 변경해 +, - 8또는 16을 더한뒤 common.conf에 sql\_first\_offset= 에 입력합니다. \
    (기본적으로 먼저 8을 더하고 8을 �馨� 다시 16을 더하고 16을 빼어 확인을 진행하도록 합니다. ) 위의 방법으로 정상적으로 해결되면 문제 없지만 해당 값으로도 해결이 되지 않으면 서비스데스크팀에 문의.


* 디버그 로그 실행 시 아래의 부분을 확인 해야 한다. \[DALIB:BASE]\[sga\_base\_address=c00000000e3ec000 sizeof session=6528]&#x20;
*   \[DALIB:BASE]\[ \
    sga\_base\_addr: 0xc00000000e3ec000 \
    s: 0xa3c8 e: 0x9588 p: 0x9410 \
    p: 0x0528 p: 0xc558 h: 0xa450 \
    s: 0xc3d0 u: 0x0020 d: 0x25a30 \
    v: 0x10ec d: 0x20d40 s: 0x0000 \
    f: 0x0170 n: 0x0010 t: 0x25f70 \
    s: 0xa3c8 e: 0x9580 e: 1152 \
    db\_version: 0xb200300] \
    \[dalib:BASE]s: c00000000e3f63c8, e: c00000002ace3060, s: c00000002ac53060


* 예시
  1. f: 0x0170(16진수)를 10진수로 변환 \
     -> 368(hex(16진수)선택 후 다시 Dec(10진수)로 변경하면 된다.)
  2. sql\_first\_offset= 376 ( 첫번째, 368 + 8)
  3. 증상이 해결 되지 않으면, 360 입력 (두번째, 368 - 8 )
  4. 증상이 해결되지 않으면, ( 세번째 + 16, 네번째 - 16 ) 적용

</details>

<details>

<summary><strong>Data Gather Connection Pool 설정 가이드</strong></summary>

* <mark style="color:green;">**발생 고객사 : 인터파크**</mark>

## \[이슈 현상]

* idle 세션으로 인한 메모리 사용량 증가

## \[이슈 조치]

* DGServer.xml 설정 변경으로 Pool 경량화 가능\
  예시 : Data Gather\_S (Default : MAX 93)(설정 변경후 MAX 22) \
  (사내테스트기준:instance 2 x session 500)
  * Connection Pool 사용이 많아서 문제가 되는 사이트는 \
    첨부 문서 참고하여 설정 변경 가능합니다.

***

### \[이슈 조치 파일 첨부]

* [connection\_pool 설정 가이드.pptx](https://gw.ex-em.com/api/works/applets/134/docs/17662/download/65127)
* [connection\_pool\_TEST자료.pptx](https://gw.ex-em.com/api/works/applets/134/docs/17662/download/65128)

</details>

<details>

<summary><strong>Windows 환경에서 Observer 설정</strong></summary>

* <mark style="color:green;">**발생 고객사 : 동양생명**</mark>

## \[이슈 현상]

* observer Data Gather activity 체크 시 실제 사용 메모리가 아닌 가상메모리 기준으로 체크

## \[이슈 조치]

* Data Gather에 설정한 가상메모리(Xmx)보다 더 큰 값으로 obs1\_mem\_limit 설정해야함
  * windows 환경에서는 가상메모리 영역을 체크하고 Linux 에서는 리얼메모리를 체크함 Windows 도 Linux 처럼 리얼메모리를 체크 하도록 변경예정

</details>

<details>

<summary><strong>Observer에서 Data Gather activity를 체크하지 못하는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 동양생명**</mark>

## \[이슈 현상]

* obsd install.bat 파일로 서비스 등록 시 Data Gather activity check 불가

## \[이슈 원인]

* bat 파일에 기재된 binpath 경로에는 dg.act파일이 존재하지 않아 activity check 불가능

## \[이슈 조치]

* bin 디렉토리의 obsd 실행파일로 서비스 수동 등록 \
  sc create Data Gather\_OBS binPath= E:EXEM\_winData Gatherbinmxg\_obsd.exe -f E:EXEM\_winData GatherconfData Gathercommon.conf -i 10 -D -OTHERD -H E:EXEM\_winData Gather

</details>

<details>

<summary><strong>17년 5월 ->17년 9월 Release 패치시 주의사항</strong></summary>

* <mark style="color:green;">**발생 고객사 : 부산은행**</mark>

## \[이슈 현상]

* 최신 9월 패치 이후에 게더에서 ora-12899 열에 대한 값이 너무 큼 에러 발생

## \[이슈 원인]

* Data Gatherinstall.bat 수행 시 column 변경 check 로직 누락

## \[이슈 조치]

* 아래 Alter 문 3개 수행 필요 \
  (\*\* 5월 이전 버전에서 패치 시, 서데로 문의.)

```
ALTER TABLE ora_segment MODIFY 
(
segment_name   varchar2(128),
partition_name varchar2(128)
);

ALTER TABLE ora_sql_plan MODIFY
(
object_owner varchar2(128),
object_name  varchar2(128),
object_alias varchar2(261),
qblock_name  varchar2(128)
);

ALTER TABLE ora_bind_value MODIFY
(
name varchar2(128)
);
```

</details>

<details>

<summary><strong>Data Gather log file size 버그</strong></summary>

* <mark style="color:green;">**발생 고객사 : 하나대투증권**</mark>

## \[이슈 현상]

* log\_max\_size 파라메터가 존재 하지만 동작 하지 않음.

## \[이슈 조치]

* Data Gather 170412.01 이상 버전으로 패치 \
  log\_max\_size : 1개 log file 사이즈를 제한 (default=10mb)
* 설정치 이상 사이즈가 증가하면 파일 압축해서 백업해두고 새 파일에 이어서 기록하는 옵션

</details>

<details>

<summary><strong>Data Gather_Install 주의사항</strong></summary>

* <mark style="color:green;">**발생 고객사 : 현대해상삼성디스플레이서울대병원**</mark>

## \[이슈 현상]

* Data Gather\_Install 수행 시간 오래 걸림.

## \[이슈 원인]

* Install단계에서Data type(default)으로 원복 시킴.

## \[이슈 조치]

* 반드시 패치 작업 전에 서비스데스크로 문의. \
  install 시 컬럼타입 변경(유/무)선택 하도록 적용\
  Module Action등 컬럼 사이즈 변경 적용한 경우. \
  ( varchar2(64) ->varchar2(128) )

</details>

<details>

<summary><strong>PostgreSQL에 계정 추가후 로깅 안되는</strong> <strong>현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 미국삼성반도체**</mark>

## \[이슈 현상]

* PostgreSQL Repo 스키마 추가시로깅 안되는 현상.

## \[이슈 원인]

* Data Gather 스키마 체크 쿼리 오류

## \[이슈 조치]

* 1706 Release 수정(Data Gather 스키마 체크 쿼리 수정.) \
  링크 : [http://115.178.73.20:32798/issues/5193?tab=history\_com](http://115.178.73.20:32798/issues/5193?tab=history_com)[ments](http://115.178.73.20:32798/issues/5193?tab=history_com)

</details>

<details>

<summary><strong>DB패치 후 ora_db_stat 등 Summary 가 되지 않는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 푸르덴셜,농협생명,고대의료원,한국마사회**</mark>

## \[이슈 현상]

* DB패치 후List.conf 및 stat\_version 업데이트 되었지만 Summary 안됨.

## \[이슈 원인]

* list.conf 로드시 ora\_stat\_name은 갱신되나 메모리에는 갱신안되는 버그

## \[이슈 조치]

* DB 패치시 Data Gather\_S를 재기동 5.3.3\_210115.03 버전부터 수정 적용



\#List.conf #summary #stat\_version

</details>

<details>

<summary><strong>Data Gather 리소스 사용률이 높아지는 현상/문제</strong></summary>

* <mark style="color:green;">**발생 고객사 : 인터파크**</mark>

## \[이슈 현상]

1. Data Gather 리소스 사용률 높아 짐 ( cpu / mem )
2. Data Gather\_Log Error 발생 (SNDFLoader..)
3. Data Gather(SNDF File)인서트 되지 않음.
4. sndf 데이터 유실(sql\_stat\_10min 데이터)

## \[이슈 원인]

* SNDF 파칠 패킷 버전차이로 인하여무한루프 발생>Data Gather리소스 사용률 높아짐.

## \[이슈 조치]

1. 20년버전 패치시sndf.conf에 VERSION=39 입력하거나
2. Data Gather\_S( Data GatherServer.jar 파일 )패치.(5.26일 제공 예정) \
   이후 배포되는 RTS버전부터는 호환 가능하도록 수정.



\#서비스데스크팀 문의 연락 주시기 바랍니다. \
\#SNDF #Data Gather #CPU #MEM #Data Gather\_Error #VERSION

</details>

<details>

<summary><strong>20년 8월 버전 패치 시 Data Gather에서 OS STAT Socket 에러 발생 및 로깅 안되는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 일산병원**</mark>

## \[이슈 현상]

* Slave Data Gather 에서 OS STAT Socket 에러 발생 및 로깅 안되는 현상 \
  에러 메시지 : \[OS STAT] Socket (1)

## \[이슈 원인]

* Data Gather에서 used\_mem\_size 추가 수집 하면서 ORA\_DB\_OS\_NAME 테이블에는 누락되어 발생 ( 연관 일감 - 레드마인 #2152 )

## \[이슈 조치]

* ORA\_DB\_OS\_NAME 테이블에 used\_mem\_size 지표 추가 (\*택 1)
  * 각 db\_id 별로 마지막 os\_id 값 + used\_mem\_size 지표 insert
  * ORA\_DB\_OS\_NAME 데이터 delete 및 게더 재기동



\#used\_mem\_size #socket #error

</details>

<details>

<summary><strong>Windows Data Gather OBSD log에 restart 메세지 반복적으로 기록되는 현상</strong></summary>

## \[이슈 현상]

* Windows Data Gather OBSD log에 restart 메세지 반복적으로 기록되는 현상

## \[이슈 원인]

* 실제 등록 된 서비스 속성과 common.conf 간의 불일치로 인해 발생

## \[이슈 조치]

*   **등록 된 서비스 속성에 맞게 common.conf 수정**

    \
    Observer 가 정상 동작하기 위한 필수 조건

    1. 서비스명 = obs1\_cmd
    2. 실행파일경로로 등록 된 실행파일명 = 실제 실행파일명
    3. 프로세스명은 실행파일명과 동일함.
    4. 프로세스명 = obs1\_keyword, obs1\_keyword2 ( 예시 ) 등록 된 서비스 속성, \
       실제 실행파일명(.exe), common.conf 내용이 아래와 같을 경우
       1. 등록 된 서비스 속성\
          서비스명 : Data GatherServer\_Oracle\_M \
          실행파일경로 : "F:EXEMData GatherServer\_MbinData GatherServer\_Oracle\_M\_x86\_64.exe"
       2. 실제 실행파일명(.exe) 실행파일명 : Data GatherServer\_Oracle\_M\_x86\_64.exe
       3. common.conf 내용 \
          obs1\_cmd=Data GatherServer\_Oracle\_M \
          obs1\_keyword=Data GatherServer\_M\_x86\_64 \
          obs1\_keyword2=Data GatherServer\_M\_x86\_64


* 예시 )
  1. 서비스명과 obs1\_cmd 일치하므로, "PASS"
  2. 실행파일경로로 등록 된 실행파일명과 실제 실행파일명이 일치하므로, "PASS"
  3. 프로세스명과 obs1\_keyword, obs1\_keyword2 "불일치" 하므로, 아래의 방법으로 조치 Data Gather Observer common.conf 의 keyword, keyword2 를 프로세스명과 동일하게 수정 수정 전) obs1\_keyword=Data GatherServer\_M\_x86\_64 obs1\_keyword2=Data GatherServer\_M\_x86\_64 수정 후) obs1\_keyword=Data GatherServer\_Oracle\_M\_x86\_64 obs1\_keyword2=Data GatherServer\_Oracle\_M\_x86\_64
  4. Observer 재 기동



\#observer #Data Gather #Data Gather #obs #keyword&#x20;

***

### \[기타 파일 첨부]

* [\[FAQ-126\]Windows DG OBSD log에 restart 메세지 반복적으로 기록되는 현상\_20190425\_v1.docx](https://gw.ex-em.com/api/works/applets/134/docs/17613/download/65115)

</details>

<details>

<summary><strong>Data Gather service_install/uninstall.bat 파일 동작 안되는 현상</strong></summary>

## \[이슈 현상]

* Data Gather service\_install,uninstall.bat 파일 동작 안되는 현상

## \[이슈 원인]

* service\_install.bat, service\_uninstall.bat 에 기입된 실행파일과 실제 실행파일 이름 불일치

## \[이슈 조치]

* 실행 파일명 rename Oracle 추가
  1. Data GatherServer\_x86\_64.exe → Data GatherServer\_Oracle\_M\_x86\_64.exe 로 변경
  2. Data GatherServer\_x86\_64.exe → Data GatherServer\_Oracle\_S1\_x86\_64.exe 로 변경
  3. service\_install/service\_uninstal.bat 실행하여 서비스 등록 및 삭제
  4. Data Gather Observer common.conf 의 keyword 수정 후 Observer 재기동 \
     (Master, Slave)
* common.conf keyword=Process Name=실행파일명 모두 일치해야함.
  * 수정 전
    *   obs1\_keyword=Data GatherServer\_M\_x86\_64 \
        obs1\_keyword2=Data GatherServer\_M\_x86\_64

        \
        obs1\_keyword=Data GatherServer\_S1\_x86\_64 \
        obs1\_keyword2=Data GatherServer\_S1\_x86\_64
  * 수정 후
    *   obs1\_keyword=Data GatherServer\_Oracle\_M\_x86\_64 \
        obs1\_keyword2=Data GatherServer\_Oracle\_M\_x86\_64

        obs1\_keyword=Data GatherServer\_Oracle\_S1\_x86\_64 \
        obs1\_keyword2=Data GatherServer\_Oracle\_S1\_x86\_64



\#observer #Data Gather #Data Gather #obs #keyword

</details>

<details>

<summary><strong>DB Down/Boot알람 발생하지 않는 경우</strong></summary>

* <mark style="color:green;">**발생 고객사 : 기획재정부**</mark>

## \[이슈 현상]

* 특정 인스턴스에서 DB Down/Boot알람 발생하지 않음

## \[이슈 원인]

* 인스턴스 등록시 last\_db\_status 파일 생성 안되는 상황 발생. \
  Data Gather\_S 에러 메시지 : \[LAST DB STATUS] read failed server id

## \[이슈 조치]

1. 수동으로 last\_db\_status 파일 생성
2. 21년 4월 이후 배포 버전 부터 수정 \
   last\_db\_status 파일 생성 유/무 점검 필요. \
   추가문의 사항은 S.D팀으로 연락주시기 바랍니다.



\#last\_db\_status #Boot #Down #failed

</details>

<details>

<summary><strong>DB 패치가 진행되어 PA-summary 안되는 현상</strong></summary>

## \[이슈 현상]

1. PA>summary 가 안됨
2. Data Gather log Error 확인 시 insert into ora\_db\_wait\_10min () 에서 \
   bigint out of range 에러 발생

## \[이슈 원인]

* 고객사에서 최근 19c DB 사용하다가 내부적으로 19.15 이상으로 패치되어 발생
  * 19c RTS Daemon mxg\_rts 호환성
  * 19.0 \~ 19.14 : 19000
  * 19.15 이상 : 19150

## \[이슈 조치]

* 19.15 이상 호환 가능한 mxg\_rts 파일 교체 \
  2011 Release\_RTS 19.15 이상 패치파일 링크 : [https://doc.clickup.com/25540965/p/h/rbeb5-777262/899e6265f56a21b](https://doc.clickup.com/25540965/p/h/rbeb5-777262/899e6265f56)



\#DB패치 #summary안됨 #Data Gather\_Error #19.15이상 #19c

</details>

<details>

<summary><strong>18년 5월 버전으로 패치 시 주의사항</strong></summary>

## \[이슈 현상]

* 18년 5월 버전으로 패치 이후에 TBS Parameter 등 수집 안됨. \
  Slave Data Gather log 에는 java.sql.SQL Exception:The url cannot be null 에러 기록 됨

## \[이슈 원인]

* Config에서 기존 SID 연결 방식 외에 Service Name 으로 jdbc 연결 가능하도록 기능 추가 되면서 apm\_db\_info의 jdbc\_url 컬럼을 참조하여 연결 하도록 변경 됨.(Data Gather) ->기존 인스턴스들의 경우에는 jdbc\_url 컬럼 값이 null 이기 때문에 발생.

## \[이슈 조치]

* Configuration>Instance Management 에서 Save All 버튼 실행 후 \
  jdbc\_url 컬럼 값에 추가 된 데이터 확인.



\#Data Gather #TBS #parameter #servicename #jdbc\_url

</details>

<details>

<summary><strong>Data Gather 패치 시 sms.xml 사용 주의사항</strong></summary>

* <mark style="color:green;">**발생 고객사 : LGT**</mark>

## \[이슈 현상]

* 기존 버전에서 사용하던 sms.xml 파일 그대로 복사하여 사용 시 에러 발생되면서 \
  sms 전송 불가 \
  \[#MFO-Data Gather-Undefined] #1 is problem in setting. \<SMS\_DB>sms.xml java.lang.NullPointerException:null ...

## \[이슈 원인]

* 18년 5월 버전부터는 sms 기능에서 SID외 service name으로도 접속이 가능하도록 개선 되면서 sms.xml내에 접속방식에 대한 옵션이 추가 되었으나 기존에 사용하던 sms.xml 그대로 복사하면서 누락 됨.

## \[이슈 조치]

* sms.xml 파일 수정 - \<SMS\_DB>항목 중 sid 입력란에 service=false 추가 \
  ex) \
  변경 전: \<sms\_database\_sid>ora11204\</sms\_database\_sid> \
  변경 후: \<sms\_database\_sid service=false>ora11204\</sms\_database\_sid>



\#Data Gather #sms.xml

</details>

<details>

<summary><strong>Linux Data Gather Observer 정상 동작 확인 방법</strong></summary>

## \[이슈 현상]

* TEST Case )
  1. Observer 기동 중인 상태에서 DataGather 프로세스를 Down 시킨 후, \
     프로세스 재 기동 여부 확인.
  2. 1의 발생 시점에 Observer log에 restart 메세지 기록 여부 확인.
  3. MXG\_HOME 하위 .mxgrc 파일의 DG\_NAME, common\_linux.conf 의 obs1\_keyword2, DataGather 프로세스명 일치 여부 확인.
* Observer 가 정상 동작하기 위한 필수 조건 \
  .mxgrc DG\_NAME = common\_linux.conf obs1\_keyword2 = DG 프로세스명

</details>
