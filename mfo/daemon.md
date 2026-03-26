# Daemon



<details>

<summary><strong>SIGSEGV 발생 시 분석을 위해 SIGSEGV_AUTO_DUMP=1 옵션 필수 설정 필요</strong></summary>

* <mark style="color:green;">**발생 고객사 : EXEM**</mark>

## 내용

24년 1월 이후 빌드 된 데몬은 아래 1 \~ 5 항목 외 등등 수정 사항 반영되어 있음.

1. **하이닉스 이천** > Lock 데이터 수집 방식 변경
   * lock 데이터를 memory offset 접근 방식이 아닌, 실제 메모리 위치에서 찾도록 변경
   * 위와 같이 수정하면서 잘못된 메모리 offset 위치에 접근하면서 발생했던 SIGSEGV 이슈 해소됨
2. **KG모빌리언스** > remote\_rts 옵션을 설정하지 않았는데도 불구하고 특정 시점에 콤마(,)를 \
   잘못 파싱 시도하면서 SIGSEGV 발생하는 현상 해소를 위해 예외 처리 추가
3. **사내 테스트** > DA Lock 테스트 중 SIGSEGV 발생 위치 발견하여 방어 코드 추가
4. **사내 테스트** > Session Manager에서 응답해야할 Session 개수가 0개거나, \
   필터 조건 적용 시 발생하던 malloc FATA 및 SIGSEGV 현상 해소를 위해 관련 예외처리 추가 (모든 OS dalib 대상으로 수정)
5. **사내 테스트** > MXG\_HOME/log에 CONF\_NAME으로 된 폴더가 없을 때 SIGSEGV 발생하는 현상 수정



※ 24년 1월 이전 빌드 된 데몬이라면 최신 DA가 반영된 데몬으로 빌드 및 패치가 필요함 \
※ 24년 1월 이후 빌드 된 데몬에서 SIGSEGV 발생한다면 분석이 필요하므로, SIGSEGV\_AUTO\_DUMP=1 옵션 필수 설정 필요함 \
( 정확한 분석을 위해 최소 3회 이상 SIGSEGV 발생한 이력이 필요 )

</details>

<details>

<summary><strong>HP 서버에서 디버그로 기동 시 lib-license: Error 0 발생하는 경우</strong></summary>

* <mark style="color:green;">**발생 고객사 : OK데이터시스템, 하나저축은행**</mark>



## 내용

* **에러 로그** \
  lib-license: ERROR 0 \
  \[FATA] Failed to get license information

1. **HP 서버에서 디버그로 기동 시 위 에러가 발생했을 때 확인 사항**&#x20;
   1. uname -a 정보
   2. 물리 코어 조회 결과 \
      명령어 : machinfo | grep "logical processor" | head -1 | awk '{print $1}'
2. **명령어 조회 시 1로 조회되는 경우**
   * 싱글 코어로 아래 링크에서 파일 다운로드 후 패치 진행
   * https://app.clickup.com/25540965/v/dc/rbeb5-194122/rbeb5-1894338
3. **명령어 조회 결과가 없거나, machinfo 조회 결과에 logical processor 정보가 없는 경우**
   * HP 버전 별 확인 후 패치가 필요함으로 QS팀 문의
4. HP가 아닌 다른 OS에서 해당 이슈 발생 시 아래 스크립트 조회 후 QS팀 문의 \
   \[ OS 별 물리 코어 수집 스크립트 ]

* Linux&#x20;
  * expr cat /proc/cpuinfo | grep "cpu cores" | tail -1 | cut -d : -f2 \* cat /proc/cpuinfo | grep "physical id" | sort -u | wc -l&#x20;
* HP-UX 11i
  * /usr/sbin/ioscan -kf | grep processor | wc -l | tr -d '\n'
* HP-UX 11.23
  * /usr/contrib/bin/machinfo | grep -i CPUS | awk '{print $5}'&#x20;
* HP-UX 11.31
  * machinfo | grep "logical processors" | head -1 | awk '{print $1}'
* Solaris&#x20;
  * kstat -m cpu\_info | grep -w core\_id | sort -u | wc -l | tr -d ' '
* AIX
  * /usr/sbin/lscfg -vp | grep proc | wc -l | tr -d ' '
* Windows
  * wmic cpu get NumberOfCores

***

◆ 관련 URL ◆

[https://app.clickup.com/t/86eqwaf3y](https://app.clickup.com/t/86eqwaf3y)

[https://app.clickup.com/t/86eqbd9c3](https://app.clickup.com/t/86eqbd9c3)

[https://doc.clickup.com/25540965/p/h/rbeb5-1894338/582cc737c060963](https://doc.clickup.com/25540965/p/h/rbeb5-1894338/582cc737c060963)

</details>

<details>

<summary><strong>23년11월 버전 이후 19C 데몬 numa_quad_option 디폴트 값 변경 건</strong></summary>

## 내용

* **numa\_quad\_option**&#x20;
  * 0 : numa 세션의 시작점을 설정할 때 세션 주소를 계산하여 numa를 구분\
    numa 세션의 주소를 가지고 계산을 하지 못할 때 세션 특정 flag를 다시 한번 확인하도록 추가 (23/11 버전 이후 디폴트값 0)&#x20;
  * 1 : numa 세션의 시작점을 설정할 때 세션 특정 flag를 사용해서 구분



* **23년 11월 버전 이후 변경사항**
  * \[기존]\
    &#x20;Oracle 19c 에 한해서만 numa\_quad\_option = 1
  * \[변경] \
    다른 모든 Oracle 버전과 동일하게 numa\_quad\_option = 0 으로 변경
  * \[변경 이유] \
    NUMA QUAD 인식은 session 의 속성을 이용하는 방식과 session 들의 정렬 상태를 이용하는 방식이 있음. 19c의 경우 session 의 속성을 이용하는 방식으로 QUAD를 인식하였으나 (23/11 이전 버전), \
    session들의 정렬 상태를 이용하는 방식을 우선하는 것이 재기동시 비정상적으로 인식될 가능성이 낮을 것으로 판단되어 \
    19C의 numa\_quad\_option(hidden) 기본 값을 다른 모든 버전과 동일하게 0 으로 변경 됨
  * \[참고] 릴리즈 버전 기준이 아닌 RTS 데몬 빌드 날짜 기준으로 23년 11월 이후 버전에 반영되어 있음.  \
    ex) 아래 버전 부터 반영됨&#x20;
    * 2407R : 5.5.1.11.240725.xx&#x20;
    * 2311R : 5.4.3.231117xx&#x20;
    * 2204R : 5.4.2.231214xx&#x20;
    * 2106R : 5.4.0.231106xx&#x20;
    * 2011R : 5.3.9.231117xx



*   **아래 두 가지 case 에 대해서 히든 옵션 추가 가이드 필요**\
    &#x20;\
    **case 1)** \
    RTS 기동 시 init sql offset - 0 ( 0xffffffff ) 로그와 함께 데몬이 정상 기동 되지 않을 경우, common.conf > numa\_quad\_option=1 히든 옵션 추가 필요

    \
    **case 2)** \
    수집 되는 session 이 누락될 때 common.conf > numa\_quad\_option=1 히든 옵션 추가 필요



</details>

<details>

<summary><strong>Oracle 19C RTS 데몬 빌드 프로세스/로드맵/지원 가능 범위</strong></summary>

* <mark style="color:green;">**발생 고객사 : EXEM**</mark>

## 내용

### \[19C RTS 데몬 빌드 프로세스 및 로드맵]

* QS 검증 진행 > 개발팀 검토 > 이슈 유무 확인 후 최종 배포 \
  (RU Patch 출시 시점 기준으로 약 2\~3주 소요)
* 현재 19.25 버전까지 검증 완료 된 상태이며, 이후 버전 검증 완료 시점 마다 19C 버전 지원 범위 업데이트 예정.
* Oracle RU Patch는 분기 별로 출시되며, 해당 일정에 따라 RTS 데몬 빌드\
  (또는 기존 데몬 호환성 확인) 예정
  *   19C RTS 데몬 빌드 로드맵 첨부 이미지 참고

      <figure><img src="../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

### \[19C 지원 가능 범위]

* 19.3 \~ 19.25
  * 버전 별 상세 분기점은 19C 설치 파일 다운로드 페이지의 설명란 참조
    * [지원 범위 상세 Click up](https://doc.clickup.com/25540965)

### \[19.15 이상 최신 DA 반영 RTS 데몬 파일 다운로드]

* [파일 다운로드 Click up](https://doc.clickup.com/25540965/p/h/rbeb5-1612898/d6c91e6d4966396)

### \[19C Premier Support 관련 참고 사항]

* 19C Premier Support 기간이 2029년 12월 31일까지 연장 됨 \
  (23ai 출시 지연에 따른 변경으로 예상 됨)

***

◆ 관련 URL ◆

* [https://app.clickup.com/t/86eqjqjb8  ](https://app.clickup.com/t/86eqjqjb8https:/doc.clickup.com/25540965/p/h/rbeb5-1613238/e36ea1e80097f40https://doc.clickup.com/25540965/p/h/rbeb5-1612898/d6c91e6d4966396)
* [https://doc.clickup.com/25540965/p/h/rbeb5-1613238/e36ea1e80097f40  ](https://app.clickup.com/t/86eqjqjb8https:/doc.clickup.com/25540965/p/h/rbeb5-1613238/e36ea1e80097f40https://doc.clickup.com/25540965/p/h/rbeb5-1612898/d6c91e6d4966396)
* [https://doc.clickup.com/25540965/p/h/rbeb5-1612898/d6c91e6d4966396](https://app.clickup.com/t/86eqjqjb8https:/doc.clickup.com/25540965/p/h/rbeb5-1613238/e36ea1e80097f40https://doc.clickup.com/25540965/p/h/rbeb5-1612898/d6c91e6d4966396)

</details>

<details>

<summary><strong>RAC환경의 RTS패치 중 발생하는 [WARN] command type 0 is invalid 로그 의미</strong></summary>

* <mark style="color:green;">**발생 고객사 : 신한카드**</mark>

## 내용&#x20;

*   RAC 환경의 RTS 한대만 선 패치 후 기동 시 rts.log에 \[WARN] 로그가 3초마다 기록 됨


* 발생 로그 : \[WARN] command type 0 is invalid
  * 내용 : Remote RTS간 주고 받는 Global Lock 패킷이 달라서 발생하며, RAC 환경에서 일부 노드의 RTS만 패치 하여 발생하는 로그&#x20;
  * 조치 : RTS 내 Global Lock 패킷 변동(24.4.12)으로 RAC 환경 패치 시에는 모든 Node의 RTS를 패치해야 정상 운영 가능

</details>

<details>

<summary><strong>24.07 버전 RTS의 CPU 사용율이 높음(과점유)</strong></summary>

* <mark style="color:green;">**발생 고객사 : 삼성반도체**</mark>

## \[이슈 현상]

* 24.07버전 패치 이후 RTS의 CPU 과점유 문제
* 패치 이전 버전의 RTS의 CPU 사용율 대비 24.07 버전의 RTS의 CPU 사용율이 20\~30% 이상 차이 남

## \[이슈 원인]

* 24.07 이전 버전 RTS sysstat 데이터 초당 1회 수집



* 24.07 버전 RTS 부터 \
  sysstat을 캐싱하는 기능이 추가되어 있어서 기본 값으로 기준 초당 10번씩 수집 \
  수집 시 전체 세션 데이터를 이용하고 있어 세션이 많아질수록 이로 인한 OS 자원 사용율에 영향을 줄 수 있음

## \[이슈 조치]

rts.conf > stat\_list\_caching\_rate=1

* **향후 조치** \
  해당 값을 디폴트 1로 변경하여 재배포 할지에 대해서는 내부 논의 후에 재 공지 예정

</details>

<details>

<summary><strong>20년 8월 Release Oracle 19.15 이상 데몬 패치 방안</strong></summary>

* <mark style="color:green;">**발생 고객사 적십자, 삼성카드**</mark>

## \[이슈 현상]

* 20년 8월 Release Oracle 19.15 이상 데몬 패치 시 PJS send wrong db ID size 에러 발생

## \[이슈 원인]

* 20년 8월 Release Oracle 19.15 이상 버전 데몬 (5.3.9.24010376 (REDHAT\_190015\_64 6.01 numa DL(build: Dec 21 2023 11:49:44)))의 경우 SK하이닉스 전용 2bytes 로 빌드된 데몬 버전이므로 패킷 호환 불가능.

## \[이슈 조치]

* 해당 버전의 데몬을 이미 다운받으신 분들은 20년 11월 버전 RTS 가 20년 8월 버전과도 호환이 가능하므로 20년 11월 버전 RTS 로 다시 다운 받아 설치/패치 적용하시기 바랍니다.
* 기존의 19C RTS 데몬 다운로드 링크의 20년 8월 Release 에 업로드 되어있던 RTS 데몬은 SK하이닉스 전용 2bytes 기준 데몬이므로, 타 고객사와 호환 불가능하여 다운로드 링크 제거 처리되었습니다.

***

◆ 관련 URL ◆

* [https://doc.clickup.com/25540965/p/h/rbeb5-1612898/d6c91e6d4966396](https://doc.clickup.com/25540965/p/h/rbeb5-1612898/d6c91e6d4966396)

</details>

<details>

<summary><strong>2311R 에서 Oracle 11.2.0.1 버전 RTS 설치 파일 버전 문제 수정</strong></summary>

* <mark style="color:green;">**발생 고객사 : EXEM**</mark>

## 내용

* 23년 11월 빌드 된 MFO\_RTS\_543\_231117.tar.gz 패키지의 rts\_MXG533\_\_\_ora\_112\_numa\_231117.tar 파일 버전 확인 시 (\_11202\_64 6.01 numa DL(build: Nov 6 2023 12:24:19)) 으로 확인되며 11.2.0.1 환경에서 설치 불가한 이슈 → 모든 OS의 11.2.0.1 버전 설치 파일 동일



* HP, Linux, AIX, SUN 버전 "112" 가 "11202" 로 빌드 되었던 버그 수정되어 재 빌드 되었으며 각 OS에서 버전 확인 완료하였습니다.
* \[[패치 파일 다운로드](https://doc.clickup.com/25540965/p/h/rbeb5-1690918/45e241190f33ae2)]

***

◆ 관련 URL ◆

[https://doc.clickup.com/25540965/p/h/rbeb5-1690918/45e241190f33ae2](https://doc.clickup.com/25540965/p/h/rbeb5-1690918/45e241190f33ae2)

</details>

<details>

<summary><strong>23년 11월 버전 - Oracle 11.2.0.1 환경 RTS Daemon 기동 안됨</strong></summary>

* <mark style="color:green;">**발생 고객사 : 나이스신용평가, 기초과학연구원**</mark>

## **\[이슈 현상]**

* 고객사 Oracle 11.2.0.1 설치를 위해,\
  \
  MFO\_RTS\_543\_231117.tar.gz 패키지의 'rts\_MXG533\_linux\_64\_ora\_112\_numa\_231117.tar' 파일 버전으로 진행 시 RTS 기동 안됨\
  \
  -> 5.4.3.23111764 (REDHAT\_11202\_64 6.01 numa DL(build: Nov 6 2023 12:24:19)) 으로 확인 되며 설치 불가 이슈 발생

## **\[이슈 원인]**

*   DA 라이브러리 버전에 따른 전체 빌드 쪽 수정하면서 문자열 처리 문제가 있어서 발생

    \
    현재는 수정이 완료된 상태인데 당시에 그 문제를 인식하지 못한 상태로 RTS가 빌드되면서 발생 되었습니다.

## **\[이슈 현상]**

* RTS 재 빌드 하여 파일 전달 및 설치 되었으며, OS 별로 취합하여 다운로드 링크 재 공지 예정

</details>

<details>

<summary><strong>PDB 개별 모니터링 지원 여부 상세</strong></summary>

* **발생 고객사 : SK하이닉스(이천) 등**

## **내용**

### \[PDB 관련 옵션 설정]

* common.conf > con\_id 옵션 : pluggable id session 에 해당하는 데이터만 수집

### \[PDB 모니터링 Spec 상세]&#x20;

* 현재 PDB 개별 모니터링 관련하여 지원되지 않는 것이 Spec.
* v$sysstat 값은 오라클 Shared Memory 상에는 없는 데이터이며, 해당 데이터를 만들기 위해서는 Oracle Shared Memory 에 있는 sysstat 값과 session stat 값을 더해서 생성할 수 있음. con\_id 옵션을 설정하게 되면 특정 con\_id 에 해당하는 session 들의 stat 값만 합하게 되므로, v$sysstat 의 값과 일치하지 않을 수 있음. \
  개발 이력 확인 결과 해외 법인의 요구로 PDB 지표를 수집하도록 개발을 진행했으나, PDB 영역의 Address 연결 동작의 신뢰성 문제로 사용하지 못했던 것으로 확인 됨.

***

◆ 관련 URL ◆

* [https://app.clickup.com/t/860rwpbnz](https://app.clickup.com/t/860rwpbnz)

</details>

<details>

<summary><strong>19년도 12월 19c RTS 버그 공유</strong></summary>

* 발생 고객사 : 수협

## \[이슈 현상]

1. **Target DB 버전이 Oracle 19c인 경우, PA에서 PQ Tree가 정상적으로 그려지지 않음**
   * [관련 레드마인](http://39.115.183.171:32798/issues/1941)&#x20;
   * 발생 원인 : Oracle 19C v$session ownerid bug로, PQ 세션의 owner id 값이 oracle spec과 다른 결과로 보여짐
   * 수정 내용 : instance id, pq coordinator id 를 ownerid 에 의존하지 않고 다른 방법으로 표현하도록 변경
   * 수정 시점 : 2019년 10월 16일 이후
2. **RTM active session 그리드 영역에서, inactive session 이 보여짐**
   * [관련 레드마인](http://39.115.183.171:32798/issues/1940)
   * 발생 원인 : 레드마인 #1941건 수정 시 고려하지 않은 instance id, pq coordinator session id 의 특정 값에 의해 inactive session 이 pq session 으로 인식되어 수집 session 으로 취급됨
   * 수정 내용 : instance id, pq coordinator session id 의 추가 조건을 두어 inactive session 의 수집 오류를 수정
   * 수정 시점 : 2020년 4월 8일 이후

## \[이슈 조치]

* 위 수정 내역들이 반영된 최신 DA RTS 데몬으로 패치 요망

</details>

<details>

<summary><strong>Oracle 19C 지원 가능 범위</strong></summary>

* <mark style="color:green;">**발생 고객사 :**</mark> <mark style="color:green;"></mark><mark style="color:green;">EXEM</mark>

## 내용

### \[19C 지원 가능 범위]

&#x20;19.15 버전을 기준으로 두 개의 RTS 파일로 나뉘어짐

* 19.15 미만 : 19.0 \~ 19.14
* 19.15 이상 : 19.15 \~ 19.22 (※ SUN OS 19.20 의 경우, 19.20 데몬으로만 지원됨)&#x20;
  * [지원 범위 상세 Click up](https://doc.clickup.com/25540965/p/h/rbeb5-1613238/e36ea1e80097f40)

### \[19.15 이상 DB Wait 수정 버전 파일 다운로드]&#x20;

* [파일 다운로드 Click up](https://doc.clickup.com/25540965/p/h/rbeb5-1612898/d6c91e6d4966396)

***

◆ 관련 URL ◆

* [https://doc.clickup.com/25540965/p/h/rbeb5-1613238/e36ea1e80097f40  ](https://doc.clickup.com/25540965/p/h/rbeb5-1613238/e36ea1e80097f40https://doc.clickup.com/25540965/p/h/rbeb5-1612898/d6c91e6d4966396)
* [https://doc.clickup.com/25540965/p/h/rbeb5-1612898/d6c91e6d4966396](https://doc.clickup.com/25540965/p/h/rbeb5-1613238/e36ea1e80097f40https://doc.clickup.com/25540965/p/h/rbeb5-1612898/d6c91e6d4966396)

</details>

<details>

<summary><strong>HP 환경 에서 RTS(spid offset failed:-2) 에러 대응 방법</strong></summary>

* <mark style="color:green;">**발생 고객사 : 수협**</mark>

## 내용

* RTS 기동시, 에러 발생(spid offset failed:-2) \
  17년 9월 Release 이후 버전 (HP 11.25 버전)에서 발생하며 \
  빌드서버(OS하위 호환성문제)를 원인으로 해당 이슈 발생 따라서 RTS 패치 필요(10202,10203) 서비스데스크팀에 문의.
* \#HP #offse #spid #-2&#x20;
* \[[링크](http://115.178.73.104:8080/pages/viewpage.action?pageId=34013243)]

</details>

<details>

<summary><strong>정식 라이선스 적용 후 데몬에서 에러 발생</strong></summary>

* <mark style="color:green;">**발생 고객사 : 네이버**</mark>

## 내용

*   RTS Daemon 정식 라이선스 적용 후 데몬에서 에러 발생 \
    에러코드: "license check error. 5:(-3) 7:(-3)" \
    -3 의 경우, 제품과 발급된 라이센스 버전 차이로 인한 Module 체크 부분에서 발생. \
    예시 : web 버전 환경에 cs 버전 라이센스가 발급 됨. \
    이런 경우, WEB 버전에 맞는 라이센스 재발급하여 교체


* <참고 에러 코드> \
  디버그 모드로 실행 시 또는 RTS 기동 중지된 경우, 표시되는 에러 번호로 어떤 라이센스 오류인지 확인할 수 있다. \
  디버그 모드시에는 -1:-1:-1 처럼 3개 에러코드가 연달아 표시된다.&#x20;
  * -1 : expired date&#x20;
  * -2 : host id&#x20;
  * -3 : module check&#x20;
  * -4 : cpu count&#x20;
  * -5 : ip address check&#x20;
  *   -9 : file open error



\#라이선스 #license #RTS #Daemon #license check error&#x20;

담당자 : 이동기

</details>

<details>

<summary><strong>SYSDBA로 접속이 불가한 경우 env 파일 수동생성하기</strong></summary>

* <mark style="color:green;">**발생 고객사 : CJ\_HR,SK핀크**</mark>

## 내용

* ORA-01017 : Invalid username/password; logon denied 에러 메시지 발생으로 \
  mke.sh 파일 sys user/pass 추가하도록수정
* 예시 :
  1. $MXG\_HOME/util/db\_setup/mke.sh 수정(sys user명 password 추가)
  2. mke.sh 수행하고 env파일 생성여부 확인
  3. 생성된 env 파일을 conf 디렉토리로 복사
     1. 상세 내용 FAQ 문서 참고

\#sysdba #env #mke

***

### \[내용 관련 파일 첨부]

* [\[FAQ-008\]sysdba 접근 불가 시 env 수동생성\_20170208\_v1.docx](https://gw.ex-em.com/api/works/applets/134/docs/17760/download/65096)

</details>

<details>

<summary><strong>mxg_rts 메모리 확인 방법</strong></summary>

* <mark style="color:green;">**발생 고객사 : 수협,금융결재원**</mark>

## 내용

* mxg\_rts 메모리 사용률이 GB 단위 사용하는 경우, 원인 측정 방법 가이드
  * 데몬이 메모리를 sga 만큼 사용하고 있다고 보고 되는 경우는 \
    shared memory 의 사용량이 표시되고 있는 상황 임.
  * 체크 : pmap -x pid (rts pid 입력)
  * 확인 : Anon 값 확인 ( 실제 swap 할당 크기 )

\#mxg\_rts #pmap #memory #swap

</details>

<details>

<summary><strong>데몬이 SGA 크기만큼의 CORE 발생 시 해결 방법</strong></summary>

## 내용

* MFO CS 3.5, 4.1 경우( ulimit -c (Core파일 크기 조정) 옵션을 .mxgrc 파일에 적용하면 됩니다.)&#x20;
* MFO 5.2부터는 RTS 데몬 내에 ulimit ?c 0에 해당되는 API가 적용되었습니다. 따라서 .mxgrc 내에 ulimit ?c 설정을 하지 않아도 됩니다. \
  추가로, Abrt \[자동버그 레포팅 툴] 이 구동 중이라면 BlackListedPaths 에 maxgauge daemon 을 등록시켜서, Core dump 제외 설정을 하여야 합니다. \
  (자세한 내용은 문서를 참고하여 주세요. )

***

### \[내용 관련 파일 첨부]

* [\[Doc ID 15002\]MFO 3.x\_4.x 데몬이 SGA 크기만큼의 CORE 발생 시 해결 방법.docx](https://gw.ex-em.com/api/works/applets/134/docs/17758/download/65095)

</details>

<details>

<summary><strong>Daemon설치시 주의 사항</strong></summary>

## 내용

* Daemon dead 현상 ( sigsegv / memory fault )&#x20;

sql text buffer size 수정 / 데이터 보정 로직 추가로 인하여 발생 \
따라서

1. 20년 12월 Release 사용 권장. (ver.5.39.20120469)
2. common.conf 내 search\_sql\_child\_element\_offset=0입력 또한 삼성반도체의 AWR 대비 sql 수행횟수/시간의 오차를 최소화하기 위한 수집방식 적용 파라메터\
   기본값(ON)이지만 다수의 사이트 에서 문제가 발생되고 있는 상황으로 \
   OFF적용 하는것을 권장 하도록 함. search\_sql\_child\_element\_offset=0&#x20;



\*추가문의 사항은 S.D팀으로 연락주시기 바랍니다.

\#sigsegv #memory\_fault #sql&#x20;

[http://confluence.exem-oss.org/x/zYCrCg](http://confluence.exem-oss.org/x/zYCrCg)

</details>

<details>

<summary><strong>DADUMP 활용방안</strong></summary>

### \[내용 관련 파일 첨부]

* [DADUMP\_MANUAL\_20180103\_v6.pptx](https://gw.ex-em.com/api/works/applets/134/docs/17747/download/65129)

</details>

<details>

<summary><strong>HP 환경 에서 RTS(Error : 40040600) 에러 대응 방법</strong></summary>

* <mark style="color:green;">**발생 고객사 : 글로벌로직스**</mark>

## 내용

* 1810데몬 패치시, 에러 발생 ( Error Code : 40040400 / 40040600 )&#x20;
* 빌드서버(OS하위 호환성문제)를 원인으로 해당 이슈 발생 따라서 \
  RTS 패치 필요( hp\_9206 ver. ) 서비스데스크팀에 문의.

\#HP #40040400 #40040600 #Broken pipe \
링크 : [http://115.178.73.104:8080/pages/viewpage.action?pageId=34013268](http://115.178.73.104:8080/pages/viewpage.action?pageId=34013268)

</details>

<details>

<summary><strong>19c RTS Daemon 패치 가이드</strong></summary>

## 내용

1. exem\_platformjs.jar 파일 교체
2. 19c Daemon 설치
   1. PlatformJSsvcwwwWEB-INFlibexem\_platformjs.jar 파일 교체
   2. config 에서 인스턴스 등록 시 12c 선택
   3. install 시 script 실행 여부'n'으로 설정



\#19c #PlatformJS #Daemon #rts&#x20;

[http://confu.ex-em.com/pages/viewpage.action?pageId=38567947](http://confu.ex-em.com/pages/viewpage.action?pageId=38567947)

</details>

<details>

<summary><strong>AIX maxgauge process memory 사용량 과다</strong></summary>

* <mark style="color:green;">**발생 고객사 : 공영홈쇼핑**</mark>

### **\[**&#xC774;슈 현&#xC0C1;**]**

* svmon 명령어로 조회했을때 rts의 메모리 사용량이 \
  Oracle의 Shared memory 와 비슷한 사용량으로 보이는 현상

### **\[**&#xC774;슈 원&#xC778;**]**

* Oracle 의 Shared Memory 를 Attatch 하여 데이터를 가져오기 때문이며, \
  MaxGauge 프로세스는 Oracle 의 공유 메모리 영역인 Non-private Memory (Shared Memory) 를 접근하여 사용하기 때문에, svmon,prstat 로 확인한 값은 Shared Memory 를 합산하여 보여주게 됨&#x20;
* AIX/ Solaris 와 같은 Unix 환경에서 svmon,prstat 과 같은 OS 자원 사용량 체크 유틸리티로 사용하였을때, mxg\_rts 의 메모리 사용률이 비정상적으로 높게 사용되는 것 처럼 보이는 현상
* topas -U maxgauge -P 명령어를 통하여 실제 메모리 사용량 확인 가능



</details>

<details>

<summary><strong>Data Gather 서비스 동록시 주의사항</strong></summary>

### **\[**&#xC774;슈 현&#xC0C1;**]**

* Data Gather 서비스 등록은 되었지만 구동이 되지 되지 않아요!

### **\[**&#xC774;슈 원&#xC778;**]**

*   java\_home이 시스템 변수에 등록되었는지 확인해 주세요.

    <div align="left"><figure><img src="../.gitbook/assets/image (20).png" alt=""><figcaption></figcaption></figure></div>

</details>

<details>

<summary><strong>MFO 5.3 Release_160221 설치 후 real time monitor에서 sql_text(session manager)가 나타나지 않는 현상</strong></summary>

### **\[**&#xC774;슈 현&#xC0C1;**]**

* MFO 5.3 Release\_160221 설치 후 real time monitor에서 sql\_text(session manager)가 \
  나타나지 않는 현상

### **\[**&#xC774;슈 원&#xC778;**]**

* SGA영역에서 SQL text 주소값 설정이 잘못됨

### **\[**&#xC774;슈 조&#xCE58;**]**

* 해당 주소값을 수동으로 재설정
* mxg\_rts -c CONF\_NAME -l 5 -y 2 \
  명령 수행 결과값 중 \
  'sga\_base\_addr: 0x60000000'\
  부분에서 f: 0x0170 값을 10진수로 변경 후 +8 (또는 -8 +16 -16)한 결과값을 \
  common.conf의 sql\_first\_offset 파라미터 값으로 설정(trial and error: +8 -8 +16 -16)&#x20;
* 예시
  * f:0x0170(16진수)를 10진수로 변환 ->368
  * 368 + 8 = 376
  * sql\_first\_offset = 376 설정
  * rts 재기동 후 sql text 정상 수집

</details>

<details>

<summary><strong>중요 Daemon 수정 ( DB Down 알람 / SNDF Hang 현상 )</strong></summary>

## \[이슈 현상]

* DB Boot 가 되었지만 DB Down 알람이 사라지지 않음. Redmine #4464&#x20;
* SNDF Hnag 현상으로 Log File 삭제 안됨.Bug #4498

## \[이슈 원인]

## \[이슈 조치]

* 아래 confu 링크에 첨부 된 RTS Daemon 으로 재 설치 또는 파일 교체 필요&#x20;
* 링크 : [http://115.178.73.104:8080/pages/viewpage.action?pageId=24674318](http://115.178.73.104:8080/pages/viewpage.action?pageId=24674318)

</details>

<details>

<summary><strong>Daemon 이 죽는 경우 (Sigsegv)</strong></summary>

## \[이슈 현상]

* Debug log 에 init\_base\_addr\_set()fail 기록됨.&#x20;
* Debug log 에 sigsegv 가 기록되면서 종료됨.

## \[이슈 원인]

* maxgauge 유저와 Oracle 유저의 gid(group id)가 다른경우\
  또는 shared memory 의 mode 는 --rw-r-----(640)이상.

## \[이슈 조치]

* shared-Memory 에 실제 올라간 group 명으로 common.conf 에 추가&#x20;
* 예시 :&#x20;
  * Oracle\_group = dba&#x20;
  * Oracle\_group = oinstall

</details>

<details>

<summary><strong>MFA sqllog_gathering_count 값</strong> <strong>변경</strong></summary>

* <mark style="color:green;">**발생 고객사 : 하나대투증권**</mark>

## \[이슈 현상]

* api 과다 호출에 의한 큐 점유로 데이터 유실 발생

## \[이슈 조치]

*   rts.conf의 gathering\_count파라미터 default 값 변경 \
    (sqllog\_gathering\_count=20)

    \
    gathering count(20>1 ) 변경.

    \*금일(18/10/31) 이후 시점부터 sqllog\_gathering count=1 적용되어 Build 됩니다

</details>

<details>

<summary><strong>Windows RTS Daemon 설치 시 Maxgauge 계정 수동 생성 필요</strong></summary>

## \[이슈 현상]

* Maxgauge DB 계정 생성 및 권한 부여 단계가 빠져있어 수동으로 수행 필요

## \[이슈 조치]

* Linux 데몬의 user.sql 의 내용 동일하게 수행하여 DB 계정(Maxgauge) 생성&#x20;
  * ACCEPT user\_name prompt 'Enter MaxGauge USER :'&#x20;
  * ACCEPT password prompt 'Enter password for \&user\_name :'&#x20;
  * CREATE USER \&user\_name IDENTIFIED BY \&password;&#x20;
  * GRANT RESOURCE TO \&user\_name ;&#x20;
  * GRANT

</details>

<details>

<summary><strong>RTS Daemon이 1시간에 1번씩 SIGSEGV로 죽는 현상 발생(EXA 환경)</strong></summary>

* <mark style="color:green;">**발생 고객사 삼성SDS,NICE디앤비**</mark>

## \[이슈 현상]

* RTS Daemon 이 SIGSEGV 로 죽는 현상 - 1시간에 한번 씩.

## \[이슈 원인]

* dcli 수행 시 기본으로 10만라인 까지만 리턴이 가능한데 flashcachecontent 데이터가 많은 사이트의 경우 스크립트 수행 시 에러 반환되어 SIGSEGV 발생

## \[이슈 조치]

*   flashcachecontent 수집 관련 스크립트 수정하여 maxlines 옵션 설정해 준다.

    1. Flashcacheall.sh 수행해서 나온 line 수 확인
       * 설치경로confCONF\_NAMEscript 폴더에서 Flashcacheall.sh 파일을 아래 내용으로 수행 \
         $MXG\_DCLI/dcli -g cell\_group "cellcli -e list flashcachecontent where dbUniqueName='DB명' detail">./test.out
       * vi test.out 파일 열기하여, : set number 기능으로 마지막 줄 번호를 확인한다.
    2. 스크립트 수정하여 maxlines 옵션 설정
       * 설치경로confCONF\_NAMEscript 폴더 내에 있는, "get\_cell\_flash\_all.sh" 파일 열어서 --maxlines=1000000 옵션 추가 (마지막 줄 번호 이상으로) \
         $MXG\_DCLI/dcli -g $1/cell\_group --maxlines=1000000 "cellcli -e list flashcachecontent where dbUniqueName=$2 detail">$1/flashcacheall.out



링크 : http://10.10.32.100:32798/issues/4392?tab=history\_comments

</details>

<details>

<summary><strong>OS 패치 후 RTS Daemon이 구동되지 않을 경우 **</strong></summary>

## \[이슈 현상]

* OS 패치 후 Daemon 이 구동되지 않습니다.!!! ( RTS.log 에 shm not set error 기록됨.)

## \[이슈 조치]

* env / list.conf 재생성 으로 해결됨.

</details>

<details>

<summary><strong>System Monitor 실행 후 RTS Daemon log에 에러 발생 **</strong></summary>

## \[이슈 현상]

* system Monitor 실행 후 Daemon log 에 bind port 에러가 발생되는 경우

## \[이슈 조치]

* Client 설치 경로에 HostInfo.ini 파일 패치 (2014년도 이후 버전)&#x20;
* 다운로드 경로&#x20;
  * confu 에서 다운로드 받으실수 있습니다. ( MFO\_CS\_Release 폴더 )
    * \*2014 년도 이후의 Setup file 에는 수정된 hostinfo.ini 파일이 반영되어 있음

</details>

<details>

<summary><strong>RAC 환경에서 타 노드의 세션 정보가 수집 되는 경우</strong></summary>

## **\[이슈 현상]**

* RAC 환경에서 타 노드의 세션 정보가 수집 되는 현상이 발생

## **\[이슈 원인]**

* PQ Session을 수집하는 과정에서 발생되는 현상이며 \
  inst\_id 옵션을 추가하여 자신의 inst\_id 에 해당하는 세션 정보를 수집하도록 개선

## **\[이슈 조치]**

* 5.33.17022868 버전 이상의 RTS 데몬 교체 및 \
  common.conf 내에 inst\_id 옵션에 자신의 RAC 노드 번호를 기입

</details>

<details>

<summary><strong>RTS SIGSEGV 발생 시 DADUMP 이용 방법</strong></summary>

## \[이슈 현상]

* RTS Daemon 기동 후 SIGSEGV 발생

## \[이슈 조치]

1. OS / DB Ver 해당 환경에 맞는 dadump 파일을 target 서버에 업로드 \
   File Location : $MXG\_HOME/bin
2. dadump 실행파일의 권한 확인 \
   -rwxr--r-- : (744)
3. dadump 수행하여 dump 생성&#x20;

* 예시 : OS는 Linux / DB Version은 11.2.0.4 일 경우
  1. $MXG\_HOME/bin 에 dadump1120464 실행 파일 업로드
  2. chmod 744 dadump1120464
  3. dadump1120464 -c $CONF\_NAME -o $MXG\_HOME/log/maxgauge/dadump\_$(date '+%Y-%m-%d').log

</details>

<details>

<summary><strong>rts.conf 파일에 listener= 파라미터 값을 입력 해줬는데도 불구하고 리스너 다운 발생(SUN/HP 환경)</strong></summary>

## \[이슈 현상]

* rts.conf 파일에 listener= 파라미터 값을 입력 해줬는데도 불구하고 리스너 다운 발생 (SUN / HP 환경에 해당 됨)

## \[이슈 원인]

* netstat -an | grep -w \*.1521 | grep LISTEN | wc -l 이 명령어가 데몬에서 리스너 정보 가져오는 방식인데 중간에 grep -w 뒤의 \*(별)이 특정 서버들에서는 첫번째 문자로 인식을 할 수 없는 경우가 있어서 발생

## \[이슈 조치]

\*(별) 앞에 한 단어를 의미하는 .(점)만 붙여주면 됨.

1. netstat -an | grep -w ._.1521_ | grep LISTEN | wc -l 안될 시 쌍따옴표로 묶어서 확인 \
   netstat -an | grep -w ..1521 | grep LISTEN | wc -l 위 명령어로 조회 시 값이 1인지 확인
2. 확인 된 명령어를 참고하여 그대로 Listener= 에 넣어준다. \
   ex) Listener=..1521 or Listener=..1521

</details>

<details>

<summary><strong>Windows RTS 설치 후 Tablespace 데이터 수집 및 조회 안되는 현상</strong></summary>

## \[이슈 현상]

* 9월 Release Windows RTS 설치 후 Tablespace 데이터 수집 및 조회 안되는 현상

## \[이슈 원인]

* 9월 Release Windows RTS 설치 시 XM$KTFBUE / XM$KTFBFE 뷰 생성되지 않음.

## \[이슈 조치]

* RTS 설치 후 수동으로 XM$KTFBUE / XM$KTFBFE 뷰 생성 \
  create or replace view XM$KTFBUE as select \* from X$KTFBUE; \
  create or replace view XM$KTFBFE as select \* from X$KTFBFE; \
  추후 Release 에 반영 예정

</details>

<details>

<summary><strong>HP 환경 에서 RTS_sigsegv 에러 조치 방법</strong></summary>

* <mark style="color:green;">**발생 고객사 매그나칩,하이닉스,한국금융증권,DB손해보험**</mark>

## \[이슈 현상]

* 간헐적으로RTS 죽음(sigsegv에러 발생)

## \[이슈 원인]

* Prev SQL address의 Garbage addres로 인한SIGSEGV현상

## \[이슈 조치]

* SIGSEGV내용에 DA:220dxxx로 시작하는 값이 있으면 garbage address에 대한 예외 처리 적용한 RTS로 교체 \
  링크 : \
  [11203v](https://app.gitbook.com/s/hswyiZtjGWUOV5Qqm5U5/undefined-1/1.-dotnet-agent-iis)  \
  [12201v ](https://app.gitbook.com/s/nizISEHGu9Pa4ey1VTgb/)

</details>

<details>

<summary><strong>RTS데몬의 CPU사용률이 비정상적으로 높게 기동되는 현상</strong></summary>

* **발생 고객사 : 티시스,삼성카드,주택금융공사,하나대투증권**

## **\[**&#xC774;슈 현&#xC0C1;**]**

RTS데몬 CPU사용률 급증/top process list수집 안되는 경우 발생.

## **\[**&#xC774;슈 조&#xCE58;**]**

* rts.conf (Top Process Interval=60변경) \
  ( Default 3sec>60sec 변경. ) \
  레드마인 BUG #3704 \
  스펙 \
  -RTM( Process Monitor )동작 영향 없음. \
  -PA ( apm\_top\_process\_list )테이블 로깅 \
  -interval:3 (1분에 20회 수집/분단위 제공) \
  -interval:60(1분에 1회 수집/분단위 제공)
  * 21년 6월 Release 이후 부터 Default 값 변경(60)

## **\[기타 내용]**

\#서비스데스크팀 문의 연락 주시기 바랍니다. #top\_process\_interval #cpu #process

</details>

<details>

<summary><strong>CPU over count로 OBSD에 의하여 재기동되는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 부산은행**</mark>

## \[이슈 현상]

* Data Gather PlatformJS RTS가 obsd에 의하여 재기동 되는데 \
  CPU over count 가 찍혀 있는 현상

## \[이슈 원인]

* 기본적으로 obsd 설정 값 obs1\_cpu\_limit=80로 되어있으나 \
  obsd는 “API return value \* CORE 개수” 값으로 사용률을 체크하기 때문

## \[이슈 조치]

* obsd1\_cpu\_limit 설정 값을 core 개수를 고려하여 변경

</details>

<details>

<summary><strong>xview 수집 기능을 OFF시 SQL 10min 수집 안되는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 고용정보원**</mark>

## \[이슈 현상]

* xview 수집 기능을 OFF시(xview\_limit=0으로 변경) SQL 10min 수집 안되는 현상 발생

## \[이슈 원인]

* SQL Stat 자체가 XView 수집 데이터를 활용하여 서머리하는 구조이기 때문에, \
  xview\_limit을 0으로 설정 시 XView 수집 스레드 자체를 생성하지 않기 때문에 스펙적으로 SQL 10min 수집 불가

## \[이슈 조치]

* xview 수집을 OFF시 Thread도 생성되지 않기 때문에 SQL10min 서머리도 수집 불가능

</details>

<details>

<summary><strong>Bind 수집 시, DB 서버 리소스 사용률 증가</strong></summary>

## \[이슈 현상]

* version count가 높은 sql 조회 시 리소스 사용 증가

## \[이슈 조치]

*   Configuration>AWR 옵션 체크하여 Bind 변수 수집방식 변경 \
    default 수집 방식 : v$sql\_bind\_capture 조회하여 수집\
    AWR 수집 방식 : awr table(dba\_hist\_sqlbind) 조회하여 수집


* 참고 : AWR View(dba\_hist\_sqlbind) 조회는 라이선스 추가 구매 시 사용할 수 있으므로 \
  라이선스 확인이 필요합니다.

</details>

<details>

<summary><strong>RTS Daemon이 기동 시 SIGSEGV 로 죽는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 농어촌공사,노틸러스 효성,한화S\&C**</mark>

## \[이슈 현상]

* RTS Daemon 이 SIGSEGV 로 죽는 현상 \
  (\*\*Debug 로그 확인 결과>그룹 권한 및 ipcs 정보 등 문제 없이 Data Gather와 데이터 Send OK 이후 갑자기 SIGSEGV 발생)

## \[이슈 원인]

* OSLib 로드 시 에러 발생

## \[이슈 조치]

* common.conf 에서 cpu100=4 설정(sun환경에서는 NetInfo 정보수집 기능 OFF 옵션)

### \[기타 내용]

* cpu100=4로 설정 시 cpu 계산 옵션은 0으로 동작할 것으로 예상되고 \
  CPU%가 100%를 초과할 경우가 발생할 것 같습니다.

</details>

<details>

<summary><strong>mxg_obsd 프로세스가 여러개 생성되는 현상</strong></summary>

## \[이슈 현상]

* mxg\_obsd 프로세스가 계속 생성되는 현상

## \[이슈 원인]

* RTS Daemon 설치 경로(CONF\_NAME)가 소문자로 설정되어 있을 경우 발생

## \[이슈 조치]

* 해당 현상이 발생할 경우 CONF\_NAME 소문자 설정 확인 후 대문자로 변경 및 재 확인. CONF\_NAME 은 대문자로 사용 해야 함.



\#mxg\_obsd #CONF\_NAME #소문자

</details>

<details>

<summary><strong>RTM Lock Tree 내 Holder Session 누락 현상</strong></summary>

* <mark style="color:green;">**발생**</mark> <mark style="color:green;">**고객사 : 하이닉스\_청주**</mark>

## \[이슈 현상]

* 12c이상 버전에서 TM Lock 발생시 Holder Session 누락으로 Lock Tree 표현 안됨.

## \[이슈 원인]

* Waiting Session 의 enqueue 리소스와 동일한 enqueue \
  리소스를 갖는 session 을 찾지 못하는 경우.

## \[이슈 조치]

*   Holder Session 이 보유한 enqueue 리소스 탐색 로직 수정 \
    임시 조치 18년 10월 Release 기준에서 패치 파일 적용.

    1. Client 패치 (ver 5.3.3.181010.05)
    2. RTS 패치 : (ver 5.34.190723)&#x20;

    19년 8월 Release 이후 버전부터 수정 됨.
* 패치 필요시 서비스 데스크 팀에 문의 하시기 바랍니다.



\#lock #holder #하이닉스

</details>

<details>

<summary><strong>19년 12월 RTS 설치 시 서비스 기동되지 않음</strong></summary>

* <mark style="color:green;">**발생 고객사 : 한화S\&C**</mark>

## \[이슈 현상]

* RTS Daemon 설치 직후 서비스 기동되지 않음.

## \[이슈 원인]

* log.conf 의 rts.log 경로가 설정되어있지 않아 기동되지 않음.

## \[이슈 조치]

*   log.conf 에 rts.log 경로 지정. \
    상세 \
    debug 포함 된 행에서 rts.log 경로를 올바르게 설정해주고 \
    나머지 행들은 모두 주석(#)처리. \
    \*_.\*_ : rts.log 에 debug log 를 포함하여 기록. (rts.log file size 급증) \
    \*.!debug : rts.log 에 debug log 를 제외하여 기록.

    <figure><img src="../.gitbook/assets/image (39).png" alt=""><figcaption></figcaption></figure>



\#Windows #log.conf #rts.log

</details>

<details>

<summary><strong>Windows RTS Daemon 설치 후 기동 안되는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 국립암센터,한화S\&C**</mark>

## \[이슈 현상]

* 설치 후 log에 DB NAME: Error 발생하며 Daemon 기동 안되는 현상

## \[이슈 원인]

* 설치 시 입력한 ipc\_key 값과 DB NAME 의 불일치로 발생

## \[이슈 조치]

* select name from v$database; 의 결과와 ipc\_key 값을 동일하게 설정



\#Windows #DB NAME #ipc\_key #RTS

</details>

<details>

<summary><strong>Slow query의 log time 과 start time 이 상이 하게 모니터링 및 수집되는 현상</strong></summary>

## \[이슈 현상]

* Slow query의 log time 과 start time 이 상이 하게 모니터링 및 수집되는 현상

## \[이슈 원인]

* 고객사 slow query file의 time format 과 sysmon의 time format이 상이 하여 발생

## \[이슈 조치]

*   고객사 slow query 파일 열어 Time format 형식 확인

    \
    해당 형식에 맞춰 Conf/instance.01 파일 SLOWQUERY\_TIME\_FORMAT 고객사 환경에 따 라 설정(첨부 파일참조) 필요

    \
    예시 : slow query file의 Time : 211105 14:13:45 ->%y%m%d %H:%M:%S %Z

\#slow query #start time #time format

***

### \[기타 파일 첨부]

* [Slowquery Time Format 문자열 설정 가이드.docx](https://gw.ex-em.com/api/works/applets/134/docs/17625/download/65143)

</details>

<details>

<summary><strong>SUN OS5.9환경mxg_rts기동 안되는 이슈</strong></summary>

* <mark style="color:green;">**발생 고객사 : L\&C,효성TNS**</mark>

## \[이슈 현상]

* rts/sndf 기동 안됨. (symbol : referenced symbol not found Killed)

## \[이슈 원인]

* Sun OS 5.9 scandir function 내부에서 사용하는 function이 없어서 발생

## \[이슈 조치]

* 문제 발생시 별도로 빌드를 진행해야 함. !!\
  문제 발생시 서비스데스크팀으로 연락 주시기 바랍니다.!!



\#scandir #sndf #rts #sunOS5.9 #ld.so.l

</details>

<details>

<summary><strong>rtsctl debug 에서 sql addr invalid 발생</strong></summary>

* <mark style="color:green;">**발생 고객사 : 한국산업안전공단,미**</mark>**국 현대**

## **\[**&#xC774;슈 현&#xC0C1;**]**

* rtsctl debug 에서 sql addr invalid 에러 발생

## **\[**&#xC774;슈 조&#xCE58;**]**

*   파일 교체 및 파라미터 적용.

    * **ignore\_sqladdr\_validation=1** : shared memory actual address 범위를 넘어가는 sql address 를 수집하기 위해 기존의 address validation 을 무시하는 옵션
      1. mxg\_rts\_\[version]h\_numa 파일을 기존 mxg\_rts 파일과 교체해준다.
      2. libxm-garbagemm.so 파일을 mxg\_rts 파일이 있는 위치에 복사를 한다.
      3. common.conf 옵션에 ignore\_sqladdr\_validation=1 추가해준다.


* 파일 링크 \
  [http://confu.ex-em.com/pages/viewpageattachments.action?pageId=33718481](http://confu.ex-em.com/pages/viewpageattachments.action?pageId=33718481)



\#rtsctl #sqlddr #invalid #Sun

</details>

<details>

<summary><strong>RTS Daemon + 19C 설치 진행 시 DALIB:DETACH_SHM SIGSEGV sig caugh 에러 발생</strong></summary>

* <mark style="color:green;">**발생 고객사 : 프라삭은행(캄보디아), 금융결제원**</mark>

## \[이슈 현상]

* 프라삭은행(캄보디아)
  * 20년 11월 Release
  * RTS Version : 5.33.2012
  * 설치환경 maxgauge OS 유저에 Oracle OS유저 권한을 그대로 줬음에도 RTS Daemon 이 DALIB:DETACH\_SHM SIGSEGV sig caught (권한부족 문제)로 죽는 현상
  * RTS log : \[DALIB:DETACH\_SHM]\[g\_shmid\_cnt=1] \[shmdt error]\[0] shmid: 452984878 shmdt: Invalid argument \[DALIB:DETACH\_SHM]\[end of DE \[SIGNAL\_HANDLER] SIGSEGV sig caught. nux:0(0) nmx:0 nlx:0(0) Sl:0 0Cl:0 0 0Sq: 0 Pm: 0 Dl: 0 Da 0 0 os:0
* 금융결제원
  * RTS 신규 설치 후 debug 기동 시 아래의 에러 발생하며 기동 불가한 현상
  * 24년 7월 Release 버전 Linux 19.21 싱글 인스턴스 ODA 환경
  * RTS Version : 5.5.1.11.240725.47
  * RTS debug log \
    ... \
    \[INFO]\[DA\_log\_message] \[checktmpfs]tmpfs size: 0 \
    \[INFO]\[DA\_log\_message] \[checktmpfs]NOT use tmpfs \
    shmat(1): Permission denied \
    \[ERRO] \[INIT\_BASE\_ADDR\_SET2] result: -3 | failed to shmat | errno: 13 \
    \[FATA]\[thread\_control\_dg\_main\_socket]\[log] signal handler is called but variable end\_thread is zero....

## \[이슈 원인]

* 프라삭은행(캄보디아) \
  asm 환경에서는 Oracle OS 유저의 그룹권한 외에도 asmadmin 그룹 권한 필요 \
  ipcs -mc 명령어 통해서 메모리 접근 필요 그룹 확인 가능 고객사 예시)&#x20;
* \[maxgauge@DC-COR-DBS-UT01 CUBT] ipcs -mc \
  IPC status from as of Thursday July 27 2023 at 2:44:28 PM +07 T ID KEY
* 금융결제원 Single 인스턴스였지만 /etc/group 에 asmadmin 그룹이 존재했으며, \
  ipcs -cm 명령어 확인 시 shared memory create group 이 asmadmin 으로 확인 됨.

## \[이슈 조치]

* maxgauge OS 유저에 asmadmin 그룹 권한 부여 이후 세션 재 접속



\#RTS #SIGSEGV #permission # DALIB:DETACH\_SHM

***

◆ 관련 URL ◆

* [https://app.clickup.com/t/86er71ha0](https://app.clickup.com/t/86er71ha0)

</details>

<details>

<summary><strong>HP-UX 환경에서 RTS Daemon Memory 과점유 현상 발생</strong></summary>

* <mark style="color:green;">**발생 고객사 : 하이닉스,삼성생명**</mark>

## \[이슈 현상]

* hp-ux 환경에서 glance 로 모니터링 하는 경우 mxg\_rts 프로세스의 Memory 과점유 현상 발생

## \[이슈 원인]

1. Oracle Shared memory 로부터 mxg\_rts 가 detach 요청하였으나 attach 되어있는 상태로 HPUX glance 의 특성상 shared memory 크기를 attach 된 프로세스의 갯수로 나눠 RSS 에 표현하여 mxg\_rts 단독으로 180gb 의 shared memory 점유로 표현
2. Obsd 의 경우 shared memory 크기를 제외한 real memory 로 체크하여 HPUX glance 상의 memory 과점유한 프로세스를 종료 시키지 못함

## \[이슈 조치]

1. mxg\_rts 가 detach 를 수행 후 스스로 프로세스 정상 종료를 하여 shared memory 로 부터 완전히 분리될 수 있도록 조치 수정 된 RTS Daemon에는 rts.conf 내에 hynix\_detached\_exit=1 옵션이 수동으로 추가 되어야 함.\
   히든옵션 (\*\* 해당옵션을 설정할 경우 Target DB가 종료되면 RTS도 함께 종료된 뒤 OBSD에 의한 재실행을 기다림 - hp-ux 5.34.19072952 ver.이상 반영 됨)
2. HPUX glance 의 RSS 를 모니터링 할 수 있도록 조치 common.conf 에서 obsd glance 관련 옵션 추가 됨 (\*\*첨부파일 참고) \
   obsd ver.190716.91

다운로드 링크 : \
http://confu.ex-em.com/pages/viewpage.action?pageId=37355559 \
최근 마지막으로 삼성반도체버전으로 lock tree 등 수정 된 데몬에는 반영되어 있음. obs1\_glance\_monitoring=1 \
obs1\_glance\_rss\_limit=1024000 \
obs1\_glance\_rss\_interval=10 \
obs1\_glance\_rss\_repeat\_count=3



\#RTS #HP-UX #mxg\_rts #메모리과점유 #Memory-Leak #glance #obsd

***

### \[기타 파일 첨부]

* [OBSD\_190716.pdf](https://gw.ex-em.com/api/works/applets/134/docs/17621/download/65140)

</details>

<details>

<summary><strong>RTS 메모리 반환 이슈 대응방법</strong></summary>

* <mark style="color:green;">**발생 고객사 : 한국무역정보통신**</mark>

## \[이슈 현상]

* Oracle DB 인스턴스를 재기동시DB기동 불가 현상 \
  RTS 메모리 점유 및 메모리가 올라가는 현상 발생

## \[이슈 원인]

* RTS가 shared memory detach되지 않으면서 메모리 점유

## \[이슈 조치]

* rts.conf에 파라메터 추가 \
  hynix\_detached\_exit=1 \
  ( DB DOWN 시에 RTS도 같이 내려가도록 수정



\#RTS #DB #Memory #Hynix #Detach #Pmap

</details>

<details>

<summary><strong>Windows RTS Daemon + 10.2.0.3 설치 진행 시 SIGSEGV 에러 발생</strong></summary>

* <mark style="color:green;">**발생 고객사 : 두산면세점**</mark>

## \[이슈 현상]

* RTS Daemon 이 SIGSEGV 로 죽는 현상 + env 재 생성 해봐도 동일

## \[이슈 원인]

* exe파일 설치 진행 시 10.2.0.3 버전 선택 했음에도 불구하고 mxg\_rts 버전 확인 결과 10.2.0.4

## \[이슈 조치]

* Windows RTS Daemon 재빌드 된 버전으로 설치 진행\
  http://confu.ex-em.com/pages/viewpage.action?pageId=31555706 \
  (\*\* 단 18년 5월 이전 Release인 경우에는 새로 빌드요청 필요)



\#RTS #10.2.0.3 #Windows #SIGSEGV

</details>

<details>

<summary><strong>EXA 버전설치시 Get_cell_stat.sh 수정 필요</strong></summary>

* <mark style="color:green;">**발생 고객사 : 성모병원**</mark>

## \[이슈 현상]

* EXA 버전 설치 고객사에서 발생 metriccurrent 조회 shell 의 CPU 사용률 증가 (약 40%)

## \[이슈 원인]

* 불필요한 데이터 수집

## \[이슈 조치]

*   Get\_cell\_stat.sh 스크립트 수정 ( 파일사이즈 감소 CPU 사용률 감소 ) \
    추후 Release부터 수정된 제품에 shell 적용

    \
    파일 : get\_cell\_stat.sh \
    내용 : 기존 $MXG\_DCLI/dcli -g $1/cell\_group "cellcli -e list metriccurrent where metrictype ='Rate' detail">$1/metriccurrent.out

    \
    변경 $MXG\_DCLI/dcli -g $1/cell\_group "cellcli -e list metriccurrent where metrictype ='Rate' and name like 'CD\_IO\_RQ\_._|CD\_IO\_BY\_._|FC\_IO\_RQ\_._|FC\_IO\_BY\_._' and objectType like 'CELLDISK|FLASHCACHE' detail">$1/metriccurrent.out



\#EXA #CPU #Get\_cell\_stat.sh #metriccurrent 담당자 : 김병오

</details>

<details>

<summary><strong>Cell Server 과도한 CPU 사용률 문제 - 2차공지.</strong></summary>

* <mark style="color:green;">**발생 고객사 : EXA 설치 고객사**</mark>

## \[이슈 현상]

* EXA Daemon 설치후 Cell Server 의 CPU 사용률이 증가됨

## \[이슈 조치]

* cellcli 유틸리티 접근 방식 개선 \
  패치 필요&#x20;
  1. Mxg\_rts 교체&#x20;
  2. Rts.conf 에 cell\_user=celladmin 추가&#x20;
  3. Data GatherServer.jar 교체 ( Slave )
* Windows 의 경우 exe 파일 교체(Service 재등록) (교체후Observer정상 동작 체크 필요)\
  링크 : [http://115.178.73.104:8080/pages/viewpage.action?pageId=34013273](http://115.178.73.104:8080/pages/viewpage.action?pageId=34013273)



\#EXA #CPU #cellcli #java

</details>

<details>

<summary><strong>rts.log 에 Disconnected 지속적으로 기록 되며 PlatformJS 와 연결이 안되는 현상</strong></summary>

* <mark style="color:green;">**발생 고객사 : 건강보험공단**</mark>

## \[이슈 현상]

1. rts.log 에 Disconnected 지속적으로 기록되며 PlatformJS 와 연결이 안되는 현상
2. debug log 에 ##############Error AUTH!!!!!!!!Err:90008 Sock:7 기록되는 현상

## \[이슈 원인]

* RTS Daemon 설치 단계에서 해당 환경에 맞지 않는 OS 타입 선택으로 인해 passwd 파일이 잘못 생성 된 경우 발생

## \[이슈 조치]

*   임시 경로에 rts.tar 압축 해제 후, 해당 OS 에 맞는 passwd 파일 교체 및 RTS Daemon start


* Linux )
  1. 임시 경로에 rts.tar (데몬 설치파일) 압축 해제
  2. cp $MXG\_HOME\_TMP/conf/passwd/linux/passwd $MXG\_HOME/conf/TIBERO163480/ Unix )
  3. 임시 경로에 rts.tar (데몬 설치파일) 압축 해제
  4. cp $MXG\_HOME\_TMP/conf/passwd/unix/passwd $MXG\_HOME/conf/TIBERO163480/



\#Disconnected #RTS #PlatformJS #passwd #90008

</details>

<details>

<summary><strong>18년 10월-Windows mxg_sndf.exe 버전 호환성 문제</strong></summary>

* <mark style="color:green;">**발생 고객사 : 현대해상**</mark>

## \[이슈 현상]

* Windows 환경 SNDF 데이터 처리 시 게더에서 패킷 에러 및 CPU 사용률 증가 \
  \[INFO ] 30.246:53949 INVALID PACKET TYPE 0 (21) \
  \[INFO ] 30.246:53949 \[SEND VALID TIME INTERVAL] 7 days \
  \[INFO ] 30.246:53949 \[READ CLIENT] 43 50 4B 54 5F 31 35 36 30 31 39 36 33 33 30 5F 00 00

## \[이슈 원인]

* Windows RTS Daemon 패키지에 포함 된 mxg\_sndf.exe 버전 호환성 문제

## \[이슈 조치]

* mxg\_sndf.exe 파일 교체 파일 \
  링크 : [http://confu.ex-em.com/pages/viewpage.action?pageId=35520518](http://confu.ex-em.com/pages/viewpage.action?pageId=35520518)



\#Data Gather #Windows #SNDF # #mxg\_sndf.exe #INVALID\_PACKET\_TYPE

</details>
