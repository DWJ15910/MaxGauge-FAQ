# Platfrom.JS

<details>

<summary><strong>로그인 시 간헐적으로 "Database List Empty" 에러 발생</strong></summary>

* <mark style="color:green;">**발생 고객사 : 삼성반도체 , 한국투자증권, 삼성카드 등**</mark>

## \[이슈 현상]

Config > Instance Management 화면에서 Instance 정보 변경 후, \
로그인 시 간헐적으로 "Database List Empty" 에러 발생

## \[이슈 원인]

1. Config > Instance Management 화면에서 Save All 버튼 클릭
2. 체크된 전체 인스턴스의 RTS 프로세서가 재생성 요청됨
3. 동시에 많은 수의 RTS 프로세서 재생성 요청이 들어오게 되면서, 정상적인 RTS 프로세서가 소멸되는 데이터 동시 처리 (동기화) 이슈가 유도됨

인스턴스 목록 조회 시 RTS 프로세서 데이터를 사용하는데, 해당 RTS 프로세서 데이터가 소멸되어 Null Point Exception 오류 상황 발생

## \[이슈 조치]

해당 이슈가 수정된 PJS 정식 배포 전까지 아래와 같이 임시 조치 가능

* Instance Management에서 한 대씩 수정하여 각각 Save All 하는 경우에는 문제 발생 안함
* 만약 정보를 수정할 인스턴스가 너무 많다면 Instance Management에서 전체 수정하여 Save All 한 후, PJS 재기동 하면 문제 현상 해소 가능

***

◆ 관련 URL ◆

* [https://app.clickup.com/t/86eqzf4qp](https://app.clickup.com/t/86eqzf4qp)

</details>

<details>

<summary><strong>5월 패치 버전 공지 (Ver5.3.3.170508.01)</strong></summary>

## 내용

*   LGT/삼성디스플레이\_레드마인 기능개선 요청건.&#x20;

    * \#4625 invalid object 조회 값이 1분 후 사라지는 현상 　&#x20;
    * \#5045 \[LGT(OSS)] Trend Comparison - maximum 개수 제한 LGT(OSS)&#x20;
    * \#5064 \[LGT(OSS)] Script Manager - Instance\_List에 Group 추가 LGT(OSS)
    * \#5065 \[LGT(OSS)] Script Manager - ASM 'Disk cont

    [http://115.178.73.104:8080/pages/viewpage.action?pageId=24936582](http://115.178.73.104:8080/pages/viewpage.action?pageId=24936582)&#x20;

</details>

<details>

<summary><strong>PlatformJS에서 Alarm sound 변경하는 방법</strong></summary>

* <mark style="color:green;">**발생 고객사 : KIS정보통신**</mark>

## 내용

* Default Alarm sound를 변경하고 싶다. \
  mp3 형식의 파일 교체.&#x20;
*   **예시**&#x20;

    1. PlatformJS\_HOMEsvcwwwMAXGAUGEsound 위치에 mp3 파일 복사
    2. 기존 sound파일의 이름과 동일하게 rename \
       critical\_sample.mp3 → critical\_ko.mp3 \
       warning\_sample.mp3 → warning\_ko.mp3
    3. User Interface Info 에서 play 버튼을 눌러 변경 확인



\#Alarm #sound #mp3

***

### \[내용 관련 파일 첨부]

* [\[FAQ-015\]PlatformJS Alarm sound 변경 방법\_20170619v1](https://gw.ex-em.com/api/works/applets/134/docs/17752/download/65097).docx

</details>

<details>

<summary><strong>내장된 JDK(v1.8)를 이용하여 PlatformJS 구동하는 방법</strong></summary>

## 내용

1. Java 폴더를 설치한 PlatformJS 폴더에 복사
2. service\_install.bat.sample 파일을 PlatformJSconfigtemplate 폴더에 복사
3. 첨부한 configuration.bat 파일 실행
4. service\_install을 실행하여 서비스 재등록
5. 등록된 서비스 실행 링크 : [www.jandi.com/file/f6aed5c851e6a8ea273fd304](https://www.jandi.com/file/f6aed5c851e6a8ea273fd304)

</details>

<details>

<summary><strong>PlatformJS 설치 후, Port 변경 후에 서비스 시작이 안됨</strong></summary>

## \[이슈 현상]

* PlatformJS 설치 후 Port 변경 후에 서비스 시작이 안됨

## \[이슈 원인]

## \[이슈 조치]

*   기존에 등록 된 서비스 삭제 후 PlatformJS 서비스 재 등록 필요 <방법>

    1. 기존에 등록 된 서비스 삭제 sc delete PlatformJS8080(서비스 이름)
    2. 관리자 모드로 cmd창 실행 ->“PlatformJS 설치 폴더bin” 이동
    3. 'PlatformJS\_Service64.exe /install' 명령어 혹은 'sc create PlatformJS\[변경된 포트] binpath= “PlatformJS



    <figure><img src=".gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary><strong>PlatformJS 설치 후 크롬 연결 시 'HTTP ERROR: 503' 에러 발생</strong></summary>

## \[이슈 현상]

* PlatformJS 설치 후 크롬 연결 시 'HTTP ERROR: 503' 에러 발생 \
  (\*\* PlatformJS Start 시 로그 확인 결과>Failed startup of context… 에러 발생되면서 파일 로드를 못함)

## \[이슈 원인]

* PlatformJS 내부적으로 H2 Console 이라는 기능에서 도메인 정보를 읽어오도록 되어 있는데 간혹 도메인이 설정되어 있지 않은 Unix/Linux 환경에서 오류 발생되면서 파일 로드를 하지 못함.

## \[이슈 조치]

* web.xml 파일에서 H2 Console 기능을 제거(첨부파일 참고)

***

### \[기타파일첨부]

* [\[FAQ-019\]PlatformJS 구동 후 URL 접속 시 HTTP ERROR 503 에러발생\_20171108.docx](https://gw.ex-em.com/api/works/applets/134/docs/17708/download/65112)

</details>

<details>

<summary><strong>PlatformJS 서비스 종료 시 5분 이상 소요되는 현상</strong></summary>

## \[이슈 현상]

* PlatformJS 서비스 중시 (5분 이상 소요)

## \[이슈 원인]

* PlatformJS 서비스 포트를 15000 번 이상 사용할 경우 발생 \
  서비스 Stop 시 %service\_port% + 50001 포트를 사용하게 됨.

## \[이슈 조치]

* service\_install.bat 파일을 열어서 stop\_port 를 65000 이하로 수정 후 서비스 재등록 \
  ( Windows service port 사용 범위 0\~65535 )\
  (\*\* 최신버전(4R)에는 stop port 는 start port + 10001 로 변경되어 적용 되어 있음.)

</details>

<details>

<summary><strong>MFT 고도화 버전 설치 시 주의사항</strong></summary>

* <mark style="color:green;">**발생 고객사 수자원공사**</mark>

## \[이슈 현상]

* PA 화면 데이터가 조회가 되지 않는 현상

## \[이슈 원인]

* MFT 고도화 버전의 경우 Partition key가 날짜+DB\_ID로 변경(230724006)되었으나 \
  PA에서 사용하는 쿼리에서는 기존 Partition key(10006230724)로 조회

## \[이슈 조치]

* apm\_web\_env 테이블의 value 어제 날짜 기준으로 수정 \
  update apm\_web\_env set value = '2022-07-23 00:00:00' where env\_key like 'CHANGED%'; \
  \*\* MFO는 해당 value 값 이상으로 MFT는 해당 value 값 초과할 때 변경되도록 설정되어 발생한 부분으로 추후 MFO와 동일하게 변경 예정

</details>

<details>

<summary><strong>PlatformJS Log 보관주기 문제</strong></summary>

## \[이슈 현상]

* 보관주기 설정을 변경하였지만이전 로그 삭제가 안됨.&#x20;
* 예시
  * log\_max\_history 90일 에서 30일로 변경시 60일 데이터가 삭제되지 않는다

## \[이슈 조치]

*   7월 Release 부터 스팩 변경 **PlatformJS Log 가 예상보다 많은 Size 를 차지할수 있으니**\
    **체크/수동으로 삭제해 주시기 바랍니다**

    \
    현재스팩 : 기동시점 부터 설정 구간(일)만 보관. \
    변경스팩 : 현재날자 기준으로 설정 구간(일)만 보관.

</details>

<details>

<summary><strong>RTM>Active Session 데이터 이상 현상</strong></summary>

## \[이슈 현상]

* RTM>Active Session에서 Delta 데이터 나오지 않음.

## \[이슈 조치]

1. 신규 설치의 경우, 12월 Release(5.3.3\_161213.01) 빌드 버전으로 진행 링크 : [http://115.178.73.104:8080/pages/viewpage.action?pageId=24215684](http://115.178.73.104:8080/pages/viewpage.action?pageId=24215684)
2. 이미 12월 릴리즈를 설치 한 고객사의 경우, (=>대법원, 한국신용정보원, 푸르덴셜, 현대홈쇼핑, 서울대병원, 남성해운, 스타벅스 등..) PlatformJS lib파일 교체 필요 \
   링크 : [http://115.178.73.104:8080/pages/viewpage.action?pageId=24215721](http://115.178.73.104:8080/pages/viewpage.action?pageId=24215721)

</details>

<details>

<summary><strong>Windows 에서 PlatformJS 2개 이상일 경우 observer 동작 이상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 삼성디스플레이**</mark>

## \[이슈 현상]

* PlatformJS 서비스 2개가 내려가면 1개만 기동 됨.

## \[이슈 원인]

* Windows 에서는 생사 감지를 process name (keyword) 으로 하는데 두 PlatformJS 의 process name (keyword) 이 동일하여 실제로 서로 다른 두 서비스를 하나의 서비스로 인식해 한 개만 기동되어 있어도 살아있다고 인지하고 나머지 하나를 기동시키지 않는 상황.

## \[이슈 조치]

1. 기존의 PlatformJS 서비스 uninstall
2. prunsrv.exe 이름 변경 ex) prunsrv2.exe
3. service\_install.bat 내용 수정 prunsrv.exe>변경 이름 ex) prunsrv.exe>prunsrv2.exe
4. 3에서 수정한 bat 실행하여 서비스 재 등록
5. common.service.conf 수정 obs1\_keyword=prunsrv 변경 이름 ob

</details>

<details>

<summary><strong>PA 조회시 query timeout발생 대응 방법</strong></summary>

* <mark style="color:green;">**발생 고객사 : 서울교정청**</mark>

## \[이슈 현상]

* PA>SQLlist 조회 시 에러 (Cannot read properties of null ...)팝업 발생 \
  또는 PA 조회시 query time out (error 0rows.. )발생.

## \[이슈 원인]

* query\_timeout 설정값(default:300(sec))이상 소요되는 쿼리 실행되는 경우 발생

## \[이슈 조치]

*   임시조치

    1. PlatformJS>config.json>query\_timeout 파라메터 변경 ( default 300(sec) 이상 변경 )
    2. PA 검색 범위 조정.(기간 및 데이터) 추후 Error 메세지 변경(개선) 예정


* 레드마인 #4592

</details>

<details>

<summary><strong>로그인 시 Cannot read property 'push' of undefined... 에러 발생</strong></summary>

## \[이슈 현상]

* 로그인 시 Cannot read property 'push' of undefined... 에러 발생.

## \[이슈 원인]

* apm\_web\_env 테이블에 잘못 된 값이 들어가 파싱에러 발생

## \[이슈 조치]

* update apm\_web\_env set CATEGORY=2 where env\_key='CHARSET' \
  (\*\*상세 내용 문서 참고)

</details>

<details>

<summary><strong>PA 특정 화면에서 조회 시 느림 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 LGT**</mark>

## \[이슈 현상]

* PA 특정 화면에서 조회 시 느림 현상 발생

## \[이슈 원인]

* 인덱스 누락으로 인한 Full Table Scan 발생

## \[이슈 조치]

* 인덱스 생성 및 PlatformJS에 sql 파일 교체 필요 \
  ( 서비스 데스크에 문의해 주세요. )

</details>

<details>

<summary><strong>Sun 환경에서 PlatformJS Observer 동작 안됨.</strong></summary>

* <mark style="color:green;">**발생 고객사 : 국립대학교**</mark>

## \[이슈 현상]

* PlatformJSCTL 유틸리티를 통한 기동/생사감지 못함.

## \[이슈 조치]

* 로직 수정 전까지 직접 PlatformJSctl 스크립트 편집 필요 \
  ( 서비스 데스크에 문의해 주세요. )

</details>

<details>

<summary><strong>Configuration>License Tab의 Expiration Date 갱신되지 않는 현상</strong></summary>

## \[이슈 현상]

* 최신 License를 포함하여 여러개의 License가 존재하는 경우 \
  Configuration>License Tab의 Expiration Date가 갱신되지 않음

## \[이슈 원인]

* 연도가 넘어간 최신의 License를 PlatformJS 가 인식하지 못함.

## \[이슈 조치]

* 최신 License를 제외한 과거 License를 모두 삭제 or 파일명 변경 \
  다음 Release 에서 개선 예정

</details>

<details>

<summary><strong>PA>SQL LIST 화면에서 SCHEMA + SQL TEXT조회 시 TIMEOUT 되는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 미래에셋자산운용**</mark>

## \[이슈 현상]

* PostgreSQL REPO환경에서 발생하며, \
  화면에서 SCHEMA 옵션과 SQL TEXT 조회 시 느리게 조회됨.

## \[이슈 원인]

* MFOPA2\_SqlList\_Create\_temp.sql 에 Schema 옵션을 조회 시 apm\_string\_data 와 SQL Text 시 apm\_sql\_list가 ora\_sql\_stat에 join을 해서 가져오는 구문. \
  apm\_string\_data와 apm\_sql\_list가 데이터가 너무 많지만 NL JOIN으로 실행 계획이 풀려 추출 시간이 길어짐.

## \[이슈 조치]

*   PlatformJS-sql-MFO\_PostgreSQL-MFOPA2\_SqlList\_Create\_temp.sql를 아래와 같이 수정함. Query는 Application에서 파라미터로 받아 동적으로 생성하는 구조로 되어 있어 조건의 내용만 외부로 빼는 수정할 수가 없어 \
    파라미터를 받는 $COMMON$ 의 위치를 변경하는 것으로 진행

    <figure><img src=".gitbook/assets/image (33).png" alt=""><figcaption></figcaption></figure>

    <figure><img src=".gitbook/assets/image (34).png" alt=""><figcaption></figcaption></figure>

    <figure><img src=".gitbook/assets/image (35).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary><strong>log4j/logback 대응방법(요약)</strong></summary>

## \[이슈 현상]

logback사용으로 인한 보안 취약점 문제 발생 ( maxgauge 는 log4j 는 사용하지 않음. )

## \[이슈 원인]

* log포맷/보관주기 관리 용도로 기존 사용

## \[이슈 조치]

1. logback 파일 패치(덮어씌우기)>재기동. \
   PlatformJS설치경로svcwwwWEB-INFliblogback-classic-1.1.3.jar\
   PlatformJS설치경로svcwwwWEB-INFliblogback-core-1.1.3.jar\
   (주의! 확장자 변경 .jar\_>.jar)
2. 22년1월 배포 버전부터는,상위버전 적용 예정 ( ver 1.1.3>>>ver 1.2.9) \
   \*자세한 사항은 공지(메일)참고.

</details>

<details>

<summary><strong>PA>Long-Term Trend 조회 및 Daily Report 출력시 그래프 끊김 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 기획재정부**</mark>

## \[이슈 현상]

* PA>Analysis Report>Daily Report \
  PA>Trend Analysis>Long-Term Trend \
  active sessions lock waiting sessions 등 그래프가 끊겨 보이는 현상. \
  avg0 max 0인 시간대의 그래프 출력시 끊겨 보이는 현상.

## \[이슈 조치]

*   수정 쿼리 적용. Improvement #3513

    링크 : [http://confluence.exem-oss.org/x/GXRBD](http://confluence.exem-oss.org/x/GXRBD)



\#그래프\_끊김 #Report #total\_sessions #Outer\_join

</details>

<details>

<summary><strong>PA>Long-Term Report 출력 시 Overview 차트 데이터 마지막 날짜 누락</strong></summary>

## \[이슈 현상]

* PA>Long-Term Report 출력 시 Overview 차트 데이터 마지막 날짜 누락되어 표시 됨 Redmine : http://115.178.73.20:32798/issues/6297?tab=history\_comments

## \[이슈 조치]

* 1월 말 Release 에 수정 버전 포함 예정

</details>

<details>

<summary><strong>PA>Total Wait 지표 안그려지는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 우리은행**</mark>

## \[이슈 현상]

* PA>Select Stat>Total Wait 지표 선택 시 그래프가 안그려지는 현상

## \[이슈 원인]

*   패치 시 Total Wait 지표는 'ORA\_EVENT\_NAME' 테이블에 자동으로 추가 되지 않음

    \>해당 지표는 list.conf 수신 시 event\_id 가장 마지막 id + 1 의 값으로 추가 됨.

## \[이슈 조치]

* ORA\_EVENT\_NAME 테이블에 수동으로 Total Wait 지표를 추가해 준다

```
INSERT
INTO   ora_event_name
SELECT db_id ,
       MAX( event_id ) + 1 ,
       'Total Wait' ,
       '' ,
       '' ,
       '' ,
       6 ,
       ‘Idle' ,
       '' ,
       '0' ,
       0
FROM   ora_event_name
GROUP  BY db_id
```



\#TotalWait #ORA\_EVENT\_NAME #WAIT\_CLASS #Idle #list.conf

</details>

<details>

<summary>R<strong>TM 로그인 시 EXA Daemon 연결 안되는 현상(버그)</strong></summary>

* <mark style="color:green;">**발생 고객사 : 신한금융투자, 한화생명**</mark>

## \[이슈 현상]

* RTM 로그인 시 connection manager>EXA 환경 RTS STATUS 빨간 색 표시 \
  PlatformJS 로그 확인 시 인피니밴드 패킷 관련 에러 발생되면서 socketclose() 됨. \
  ex) \
  \[#MFOL-00000000] \
  IOException ->\[ INSTANCE NAME ] PORID021 \[ PACKET NAME ] INFINIBANDINFO ( error packet 0x00 0x00 ) ...생략

## \[이슈 원인]

* 패킷 들어오는 속도 보다 더 빨리 분석 하려고 하여 발생되는 것으로 의심 ->인피니밴드 패킷을 전부 읽은 후 데이터 분석 하도록 변경.

## \[이슈 조치]

* PlatformJS 패치 파일 적용 \
  첨부파일 : exem\_platformjs.jar \
  [http://confu.ex-em.com/pages/viewpage.action?pageId=34013445](http://confu.ex-em.com/pages/viewpage.action?pageId=34013445) PlatformJS/svc/www/WEB-INF/lib 내에 exem\_platformjs.jar 파일과 교체

</details>

<details>

<summary><strong>19년 4월 Release의 RAC 3 node 환경에서 PA>Lock Tree 콘솔 에러 발생하는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 이마트몰**</mark>

## \[이슈 현상]

* PA>Lock Tree 데이터 보여지지 않으며 콘솔에러 발생하는 현상

## \[이슈 조치]

* 이마트몰\_Global\_Lock\_PQ.zip 패치파일 적용 \
  상세 : 아래 경로에서 파일 교체 후 PlatformJS 재 기동 PlatformJSsvcwwwMAXGAUGEPAviewsrc
* [이마트몰\_Global\_Lock\_PQ.zip](https://gw.ex-em.com/api/works/applets/134/docs/17611/download/65146)



\#Lock Tree #PQ #PA #PlatformJS #RAC\\

</details>
