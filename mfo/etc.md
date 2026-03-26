# ETC

<details>

<summary><strong>MFO-MFJ 연계 가이드</strong></summary>

* <mark style="color:green;">**발생 고객사 : EXEM**</mark>

## 내용

### \[MFO-MFJ 연계 가이드]

1. **설치 전 확인 사항**
   1. 제품별 버전 확인
      * MFO : 2022년 3월 버전부터
      * MFJ : 2021년 12월 버전부터
   2. 연계 할 InterMax PJS 주소 및 설치 경로 확인 EX) http://115.178.73.62:8082
2. **PlatformJS 옵션 설정**
   * \<PJS\_HOME>/config/config.json 파일에 InterMax PlatformJS의 IP와 Port 기입 "urls": { "mfj": "10.10.32.228:8082" ← 연계 할 MFJ의 IP주소와 Port 번호 기입 },
3. **Repository DB 설정**
   1.  InterMax 연계 컬럼 활성화를 위해 접속 유저별 Grid 설정 삭제

       <pre class="language-sql" data-overflow="wrap"><code class="lang-sql">Delete from apm_web_env where upper(env_key) like '%GRID%' and user_id=사용자id ; 
       </code></pre>
   2.  InterMax 연계 컬럼 활성화를 위한 env key 추가

       <pre class="language-sql" data-overflow="wrap"><code class="lang-sql"><strong>insert into apm_web_env(env_key, value) 
       </strong>values ('INTERMAX_URL' , 'http://10.10.32.228:8082/intermax/?txnConnect=1&#x26;mxgConnect=1') ;
       </code></pre>
4. **PlatformJS 서비스 재기동 (PJS, PJS\_OBSD)**
5. **연계 정보의 확인**
   1. RTM > MFJ 의 Active Transaction Detail View 로 연계
      * Active Sessions > 마우스 우 클릭 > Active Transaction Detail
      * Lock Tree > 마우스 우 클릭 > Active Transaction Detail
   2. PA > MFJ 의 Active Transaction Detail 로 연계 (실행중인 세션)
      * Performance Trend > 1분 Trend > Active Sessions > 마우스 우 클릭 > Active Transaction Detail
      * Performance Trend > Lock Tree > 마우스 우 클릭 > Active Transaction Detail
   3. PA > MFJ 의 Transaction Detail View 로 연계 (종료된 세션)
      * Performance Trend > 1분 Trend > Active Sessions > 마우스 우 클릭 > Transaction Detail
      * Performance Trend > Lock Tree > 마우스 우 클릭 > Transaction Detail

***

◆ 관련 URL ◆

[https://doc.clickup.com/25540965/p/h/rbeb5-1505720/e58c1e82c4859db](https://doc.clickup.com/25540965/p/h/rbeb5-1505720/e58c1e82c4859db)

</details>

<details>

<summary><strong>크롬(Chrome) 최소 버전</strong></summary>

* <mark style="color:green;">**발생 고객사 : EXEM**</mark>

## 내용

### \[ MFO 크롬(Chrome) 최소 버전 사양 ]&#x20;

※ 버전 98 이상 사용 가능

*   MFO 의 경우 화면단(FE) web worker 소스에서 사용되는 structuredClone 함수가 크롬 버전 98 (Released 2022-02-01) 버전부터 사용가능하므로 Chrome 버전이 98 이상이어야만 함.

    <figure><img src="../.gitbook/assets/image (16).png" alt=""><figcaption></figcaption></figure>

    ※ 버전 98 미만일 경우, 아래와 같은 작업 수행 시 문제 발생할 수 있습니다.

1. RTM에서 패킷 취소하고 요청하는 과정에서 문제 발생 가능
   * RTM 은 이전 인스턴스의 패킷은 취소하고 새로운 패킷 요청을 한다.
   * 이전 인스턴스 리스트에 없는 현재 인스턴스 패킷만 요청한다. \
     → 이런 과정에서 시간이 지남에 따라 문제가 발생할 수 있다고 합니다
2. Config > SMS Management , PA > RAC-EXA > 1min trend 부분에서 문제 발생 가능

</details>

<details>

<summary><strong>크롬 ( 앗 이런! ) 발생 조치 방법</strong></summary>

## 내용

*   크롬 브라우저가 비정상 동작.( 앗 이런! ) 경고 메시지 팝업 됨. \
    CS 버전과의 충돌 또는 구글 크롬 이슈로 발생\
    최근 금융결재원에서 발생된 크롬 이슈는 일반적으로 알고 있던 CS 버전과의 충돌 문제가 아니었음. 구글 크롬 이슈로 크롬 등록정보에 --no-sandbox 옵션 추가하여 해결됨.

    <div align="left"><figure><img src="../.gitbook/assets/image (17).png" alt=""><figcaption></figcaption></figure></div>

</details>

<details>

<summary><strong>Queue 밀림현상 없이 Data가 유실된다면?</strong></summary>

* <mark style="color:green;">**발생 고객사 : 현대홈쇼핑**</mark>

## 내용

* 네트워크 대역폭 제한 여부 확인 필요. \
  일반적으로 데이터가 밀리는 현상의 원인은 \
  Disk i/o 문제 이거나 conntion pool 부족입니다. \
  하지만 해당 Case 가 아닌경우 첨부 자료를 참고하여 주시기 바랍니다. \
  담당자 : 오우경

***

### \[내용 관련 파일 첨부]

[현대홈쇼핑\_데이터누락\_TC20170802\_v2.pptx](https://gw.ex-em.com/api/works/applets/134/docs/17770/download/65147)

</details>

<details>

<summary><strong>Chrome77 업데이트 이슈</strong></summary>

## 내용

*   RTM View로딩시프레임 이상\[검정화면]

    <div align="left"><figure><img src="../.gitbook/assets/image (19).png" alt=""><figcaption></figcaption></figure></div>

    1. 일시적으로 나타나는 현상이며 이후 정상 모니터링 가능
    2. Chrome 새로 고침시 반복적으로 재현 됨.

    Chrome76까지의 사용을 권장 하나 일시적으로 나타나는 현상으로사용상에 큰 지장은 없음.

\#77 #Chrome #화면이상 #크롬

</details>

<details>

<summary><strong>FAQ 정리</strong></summary>

### \[내용 관련 파일 첨부]

[FAQ 정리.pptx](https://gw.ex-em.com/api/works/applets/134/docs/17754/download/65136)

</details>

<details>

<summary><strong>MFO 5.3 Release 후보 버전(2.15) 문제점 공유</strong></summary>

## 내용

* Confu 에 등록되어 있는 2.15일 버전에 아래와 같은 문제가 있으니 참고 하시기 바랍니다.&#x20;
* **정식 Release 배포는 금주중으로 예정되어 있습니다.**\
  **(**&#x32;024-01-19 작성)

***

### \[내용 관련 파일 첨부]

* [MFO5.3\_160216\_문제점.pptx](https://gw.ex-em.com/api/works/applets/134/docs/17746/download/65137)&#x20;

</details>

<details>

<summary><strong>MFO 최신 버전 공지 (Ver5.3.3.170525.01)</strong></summary>

## 내용

* 4월 Release 문제점 보완/기능 개선 등
  * \#\[5120] Data Gather\_java 1.7 환경에서 동작 안되는 현상&#x20;
  * \#\[5153] PA-MFOPA\_SessionDetail\_SQLTab.sql 쿼리 개선&#x20;
  * \#\[4912] Data Gather\_cont\_alert\_interval 비정상 동작&#x20;
  * \#\[5067] Compress 동작시 index rebuild 에러 발생&#x20;
  * \#\[5088] observer 서비스 등록 안되는 문제 \
    (자세한 내용은 confu 페이지 참고) \
    전체 패키징 제공 \
    [http://115.178.73.104:8080/pages/viewpage.action?pageId=25624629](http://115.178.73.104:8080/pages/viewpage.action?pageId=25624629)

</details>

<details>

<summary><strong>Chrome 버전에 따른 숙지 사항 공지</strong></summary>

## 내용

1. 푸시 알람 팝업(Push Notification) 기능 사용 불가\
   ( Chrome 버전 59.xx 이후 사용 불가.)
2. https(SSL 인증) 지원 불가\
   ( 58.xx \~ 62.xx 까지 사용 불가. )
3. RTM stat change error 패치 제공 ( Chrome 66.x 버전 \~ )
   * 17년 9월 Release 기준 패치 파일

</details>

<details>

<summary><strong>OpenSSL 취약점 보안 업데이트 권고 관련</strong></summary>

* <mark style="color:green;">**발생 고객사 : 금융결제원,한국대학교육협의회**</mark>

## 내용

### \[취약점]

1. OpenSSL에서 버퍼오버플로우로 인해 발생하는 원격 코드 실행 취약점 (CVE-2022-3602)
2. OpenSSL에서 버퍼오버플로우로 인해 발생하는 서비스 거부 취약점 (CVE-2022-3786)

### &#x20;\[발생조건]

1. OpenSSL 3.0.0 \~ 3.0.6 버전 사용

### \[제품 영향도]

1. OpenSSL 3.0.0 \~ 3.0.6 버전 사용하지 않음. \*해당 사항 없음 ( Maxgauge 전모델 )&#x20;





\#OpenSSL #보안공지 #취약점&#x20;

[https://www.krcert.or.kr/data/secNoticeView.do?bulletin\_writing\_sequence=66999](https://www.krcert.or.kr/data/secNoticeView.do?bulletin_writing_sequence=66999)

</details>

<details>

<summary><strong>Chrome 버전 업데이트(66.0.3359.117)관련 (Chrome 차트에서 사용하는 canvas 사용방법 변경)</strong></summary>

## 내용

* Chrome 차트에서 사용하는 canvas 사용방법 변경 PlatformJS 패치 필요.
* \*개발팀에서는 기존 고객사 모든 설치 버전에 대해 패치 파일을 제공해 주기로 하였습니다.
* 패치 파일 필요시 S.D 에 연락 주시기 바랍니다. \
  \*4월 Release 부터 Chrome 66.x 버전 지원 됨.

</details>

<details>

<summary><strong>MFO 유저 접속 후 Connection Manager DB List 안보임</strong></summary>

* <mark style="color:green;">**발생 고객사 : 롯데면세점**</mark>

## \[이슈 현상]

*   RTM 화면 로그인 후 Connection Manager DB List Null 해당 에러 발생

    <figure><img src="../.gitbook/assets/image (37).png" alt=""><figcaption></figcaption></figure>

## \[이슈 원인]

* 접근 PC Chrome 캐시

## \[이슈 조치]

* 접근 PC Chrome 캐시 비우기 후 정상 작동 확인 ( Edge에서 접근 시 정상 작동 했었음 )



\#RTM #login #token #Connection Manager #Invalid or unexpeted token #common.Util

</details>

<details>

<summary><strong>Maxgauge 패스워드 입력 오류에 따른 현상/조치 방안</strong></summary>

* <mark style="color:green;">**발생 고객사 : 한화S\&C,웰컴저축은행**</mark>

## \[이슈 현상]

1. Library Cache Lock 대기 이벤트 과다 현상 발생(11gR2)
2. ORA-01017: invalid username/password; logon denied 발생

## \[이슈 원인]

* Maxgauge 유저 패스워드 입력 오류(체크 필요)



\#ORA-01017 #jdbc #Library Cache Lock

</details>
