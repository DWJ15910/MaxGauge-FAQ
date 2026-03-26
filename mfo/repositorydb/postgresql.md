# PostgreSQL

<details>

<summary><strong>RepoDB PostgreSQL15.10 버전 패키징 파일 (Windows용 PgAdmin4 8.14 포함)</strong></summary>

* <mark style="color:green;">**발생 고객사 : EXEM**</mark>

## 내용

*   PostgreSQL 15.2 (CVE-2024-10979) , pgAdmin4 (CVE-2024-3116) 보안 취약점 조치사항으로 Repository DB 버전 및 PgAdmin4 버전 업그레이드 필요 \
    (\*PgAdmin4는 윈도우 패키징 파일 내부에 포함)

    <figure><img src="../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

    <figure><img src="../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

### \[세부 버전]

* Linux PG: 15.10
* Window PG : 15.10 (PgAdmin4 : 8.14)

### \[패키징 파일 다운로드 / 지원가능 OS 범위 / linux 추가 라이브러리]

* [링크](https://doc.clickup.com/25540965/p/h/rbeb5-2274858/172abe667965430)

### \[패키징 테스트 환경]

* Linux : CentOS(7-8), Rocky9, ubuntu18.04, 22.04 버전
* Windows : Windows Server 2016, 2019, 2022 버전

### \[보안업데이트 내용 참고]

1. [PostgreSQL 버전15.9 미만 보안 업데이트 권고](https://www.krcert.or.kr/kr/bbs/view.do?searchCnd=\&bbsId=B0000133\&searchWrd=\&menuNo=205020\&pageIndex=1\&categoryCode=\&nttId=71589)
2. [pgAdmin4 버전 8.4 미만 보안 업데이트 권고](https://knvd.krcert.or.kr/detailSecNo.do?IDX=6169)

</details>

<details>

<summary><strong>PostgreSQL 15.2 (CVE-2024-10979) , pgAdmin4 (CVE-2024-3116) 보안 취약점 으로 인한 15.10 버전으로 마이너 업그레이드 가이드</strong></summary>

* 발생 고객사 : 토스뱅크

## 내용

● **보안 취약점 안내**

1.  MFO Repo DB로 제공하던 PostgreSQL 15.3, 15.2 버전이 PostgreSQL PL/Perl에서 발생하는 임의 코드 실행 취약점(CVE-2024-10979) 버전에 해당하여 \
    해당 버전을 취약점 해결된 최신 버전인 15.10 버전으로 업그레이드 필요

    <figure><img src="../../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>
2.  위 패키지에 포함된 pgsql 관리도구 pgAdmin4 버전 8.2에서 원격 코드 실행(RCE) 취약점(CVE-2024-3116) 또한 확인하여 pgAdmin4 버전 업그레이드 필요

    <figure><img src="../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

● **사내 리눅스 pg15.2 환경에서 15.10 버전으로 업그레이드 후 MFO 운영에 문제가 없음을 확인함**

● **향후 조치**

1. 현재 제공되는 pg15.2 버전과 동일하게 pg 15.10 버전 패키징 후 제공
2. 패키징에 포함된 pgAdmin4 버전 8.5 이상 제공

위와 같이 보안 업데이트 내용 확인하여 25년 1월 중순중으로 pg15.10 버전 패키징하여 제공할 예정입니다.

***

## \[보안업데이트 내용 참고]

1. [pg15.9 미만 보안 업데이트 권고](https://www.krcert.or.kr/kr/bbs/view.do?searchCnd=\&bbsId=B0000133\&searchWrd=\&menuNo=205020\&pageIndex=1\&categoryCode=\&nttId=71589)&#x20;
2. [pgAdmin4 버전 8.4 미만 보안 업데이트 권고](https://knvd.krcert.or.kr/detailSecNo.do?IDX=6169)

* [pg 15.10 설치(소스파일 방식) 및 데이터 이관 가이드](https://doc.clickup.com/25540965/p/h/rbeb5-2016598/28933822ecd050c)
* [postgreSQL Minor Upgrade 가이드](https://blog.ex-em.com/1722)
* [postgreSQL Downloads](https://www.postgresql.org/download/)

</details>

<details>

<summary><strong>PostgresSQL OS 지원 범위</strong></summary>

## 내용

### \[OS별 PostgresSQL 15.2v 지원 여부]

*   아래 사진 확인

    <div align="left"><figure><img src="../../.gitbook/assets/image (13).png" alt=""><figcaption></figcaption></figure></div>

### \[ DB 설치 파일 ]

* [다운로드](https://app.clickup.com/25540965/v/dc/rbeb5-194122/rbeb5-163755)

### \[ 참고자료 ]

* [redhat 지원범위](https://www.postgresql.org/download/linux/redhat/) &#x20;
* [ubuntu 지원범위](https://www.postgresql.org/download/linux/ubuntu/)&#x20;
* [windows 지원범위](https://www.postgresql.org/download/windows/)&#x20;

### \[ 참고사항 ]&#x20;

Windows Server 2019 환경 내 PostgreSQL을 설치하였을 때 \
VCRUNTIME140.dll이 없어 설치가 안되는 현상이 발생하였으나 Visual Studio 2015 VC++런타임 라이브러리 설치를 통해 해결&#x20;

([https://www.microsoft.com/ko-kr/download/confirmation.aspx?id=48145](https://www.microsoft.com/en-us/download/404-page))

***

◆ 관련 URL ◆

* [https://app.clickup.com/25540965/v/dc/rbeb5-194122/rbeb5-1637558](https://app.clickup.com/25540965/v/dc/rbeb5-194122/rbeb5-1637558)



</details>

<details>

<summary><strong>PostgreSQL Repository - AGE 관리 가이드</strong></summary>

## 내용

1. PostgreSQL에 등록되어 있는 모든 DB가 관리 대상인 이유?
2. 모든 DB 대상에 대해 Vacuum 수행 방법.
3. DB 간소화 방법 ( DB 제거/생성 방법) age/vacuum 관련 내용이 정리되어 있습니다. 업무에 해당 문서를 참고해 주세요. 추가로 문제가 있는 내용은 서비스데스크에 공유 요청 드립니다.

***

### \[내용 관련 파일 첨부]

* [PG Repository - AGE 관리 가이드.pptx](https://gw.ex-em.com/api/works/applets/134/docs/17734/download/65142)

</details>

<details>

<summary><strong>PostgreSQL Error Log 활용 가이드</strong></summary>

## 내용

1. PostgreSQL Error Log 관련 parameter 설정 방법 ( 보관주기 / Log Level 설정 )
2. 기능개선 예정 ( log 압축/삭제 기능 ) Install Package 에서는 기본값으로 PostgreSQL\_log File 이 생성 되지 않도록 되어 있습니다.(기본값 변경 예정) \
   해당 문서를 참고하여상황에 맞게 사용하시면 되겠습니다.

***

### \[내용 관련 파일 첨부]

* [PG Error Log 활용 가이드.pptx](https://gw.ex-em.com/api/works/applets/134/docs/17733/download/65141)

</details>

<details>

<summary><strong>8월 Release 설치후 Retention days 설정 해도 Partition Table 삭제 안되는 현상</strong></summary>

## \[이슈 현상]

* Data Gather 5.3.2 8월 Release+PostgreSQL Repository 환경에서 발생하고, \
  8월 Release 설치후 Retention days 설정 해도 Partition Table 삭제 안되는 현상

## \[이슈 원인]

* Data Gather 내에 프로시져 수정

## \[이슈 조치]

* 변경 된 프로시져 재생성 필요 \
  예시 : 첨부 된 mxg\_partition\_drop.sql 실행
* [mxg\_partition\_drop.sql](https://gw.ex-em.com/api/works/applets/134/docs/17713/download/65139)

</details>

<details>

<summary><strong>2020년도 신규/추가 설치시 trigger 미생성 문제 발생</strong></summary>

## \[이슈 현상]

*   PostgreSQL Repository를 사용하고 2020년 이후 등록한 Instance의 자식 테이블(partition table) 에 데이터가 저장되지 않는 현상 \
    모 테이블에, 트리거 미 생성. ( 모 테이블에 데이터가 쌓이고 있음. )

    <div align="left"><figure><img src="../../.gitbook/assets/image (28).png" alt=""><figcaption></figcaption></figure></div>

## \[이슈 원인]

* 파티션 연결 프로시저의 문제로, 모 테이블에 트리거 생성 오류\
  파티션 트리거 미생성되어 Partition Table에 데이터가 저장되지 않음. \
  내부 trigger 자체에서 201n년도에서 202n년도 변경에 대하여 연도 변경으로 인지하여 바로 적용되지 않아 발생

## \[이슈 조치]



1. 프로시저 수행 ‘create\_trigger\_function.sql’
   *   현재 등록되어 있는 Instance 에 대하여 바로 조치 가능 \
       ( 단 추후 신규 인스턴스 등록시 해당 현상에 대한 조치 필요 함. )

       <div align="left"><figure><img src="../../.gitbook/assets/image (31).png" alt=""><figcaption></figcaption></figure></div>
2.  181008.05\_alert\_file\_07\_plan 버전으로 패치

    영구적 해결 방법 \
    2-1. 181008.05\_alert\_file\_07\_plan\_한전.tar 압축 해제. \
    ( Data GatherServer.jar 및 exe 파일을 교체 ) \
    ( 주의 . 파일 교체 시, 파일 네임이 동일한지 체크 필요. )

    <figure><img src="../../.gitbook/assets/image (32).png" alt=""><figcaption></figcaption></figure>

*   2-2. Install 수행.

    한전에서 발생한 sql plan 쿼리 결과 값 처리 중 오버플로우 발생에 따른, 컬럼 변경 선택 항목입니다. ( Y 선택시, ORA\_SQL\_PLAN 테이블의 cost, bytes 컬럼을 numeric으로 변경 )

    <div align="left"><figure><img src="../../.gitbook/assets/image (29).png" alt=""><figcaption></figcaption></figure></div>


*   2-3. 트리거 정상 생성.

    패치파일 호환성 \
    (1) 1810 Ver>181008.05\_alert\_file\_07\_plan 버전으로 패치 \
    (2) 1911 Ver>191106.01\_trigger.tar 버전으로 패치 상위 버전인 경우에는 발드시S.D팀으로 연락/가이드 받으시기 바랍니다.

    <div align="left"><figure><img src="../../.gitbook/assets/image (30).png" alt=""><figcaption></figcaption></figure></div>



</details>

<details>

<summary><strong>대량의 Oracle Alert Log 등록시 Save 되지 않는 현상 발생</strong></summary>

* <mark style="color:green;">**발생 고객사 : 우리은행**</mark>

## \[이슈 현상]

* Oracle Alert Log 약 50 여개 이상 등록 시 SAVE 되지 않는 현상. \
  Console Error : value too long for type character varying

## \[이슈 원인]

* 등록하고자하는 Oracle alert log 의 길이가 alert\_tag\_value 컬럼의 길이를 초과하여 발생.

## \[이슈 조치]

* apm\_alert\_server\_tag\_value 테이블의 alert\_tag\_value 컬럼 길이를 512 → 1024 로 수정 ex)alter table public.apm\_alert\_server\_tag\_value alter column alert\_tag\_value TYPE varchar(1024)

</details>
