# < HOL 시나리오 >
![](https://github.com/ghahm/HOL-REALTIME-ANALYTICS-with-Azure-Service/blob/master/Real-Time%20Analytics2.jpg)
## (1) Event Hub에서 Azure Data Explorer(ADE)로 데이터 수집

### 1. [Azure 데이터 탐색기에서 대상 테이블 만들기](https://docs.microsoft.com/ko-kr/azure/data-explorer/ingest-data-event-hub#create-a-target-table-in-azure-data-explorer)
* Lab 01에서 생성한 Event Hub를 사용 <br><br>
* 위 링크의 테이블 생성 가이드를 참고하되 실제 테이블 생성과 json mapping 쿼리는 아래를 쿼리를 사용할 것  <br><br>
* **(ㄱ) Azure Portal에서 데이터베이스 생성하기** : TelcoDemoDB <br>
* **(ㄴ) ADX 쿼리 창에서 테이블 생성 명령어 실행**  <br>
.create table TelcoTable (CallRecTime: datetime, SwitchNum: string, CallingNum: string, CallingIMSI:string, CalledNum:string, CalledIMSI:string) <br><br>
* **(ㄷ) ADX 쿼리 창에서 데이터 수집을 위한 json mapping 정보 생성 명령어 실행**  <br>
.create table TelcoTable ingestion json mapping 'TelcoMapping' '[{"column":"CallRecTime","path":"$.callrecTime","datatype":"datetime"},{"column":"SwitchNum","path":"$.SwitchNum","datatype":"string"},{"column":"CallingNum","path":"$.CallingNum","datatype":"string"},{"column":"CallingIMSI","path":"$.CallingIMSI","datatype":"string"},{"column":"CalledNum","path":"$.CalledNum","datatype":"string"},{"column":"CalledIMSI","path":"$.CalledIMSI","datatype":"string"}]'  <br><br>
* **(ㄹ) [Event Hub 연결하기](https://docs.microsoft.com/ko-kr/azure/data-explorer/ingest-data-event-hub#connect-to-the-event-hub)** : 해당 DB 메뉴 중 Data ingestion (위 링크의 설정 예시를 참고하여 기본 Event Hub 연결하기)
<br>

### 2. 데이터 생성 시뮬레이터를 실행하고 ADE의 DB의 데이터 수집 여부 확인
**<주의>** ADE에는 데이터 수집을 위한 집계 정책(IngestionBatching policy) 이 있으며, 이는 수집 프로세스를 최적화하도록 설계되었습니다. (Small Data Chunk는 Batch로 Ingestion하는 것이 성능이 높음) 기본 정책이 5분 주기로 구성되어 있으므로 대기 시간이 발생할 수 있습니다.
<br>
<br>

### 3. 쿼리 수행하기
* **기본 쿼리** : 테이블 조회 <br>
[예시]
TelcoTable

* **기본 쿼리** : 데이터 건수 조회 <br>
[예시] <br>
TelcoTable <br>
| count

* **기본 쿼리** : 조건 조회 #1 <br>
[예시] <br>
TelcoTable <br>
| where CallRecTime > datetime(2019-04-07)

* **기본 쿼리** : 조건 조회 #2 <br>
[예시] <br>
TelcoTable <br>
| where SwitchNum == 'US' and CallRecTime > datetime(2019-04-07)

* **기본 쿼리** : 조건 조회 #3 <br>
[예시] <br>
TelcoTable <br>
| where CallRecTime > datetime(2019-04-07) <br>
| summarize count() by SwitchNum

* **분석 쿼리** : 사기성 Call 조회 <br>
[예시] <br>
TelcoTable <br> 
| project CallRecTime, SwitchNum, CallingNum, CallingIMSI, CalledNum, CalledIMSI <br> 
| join kind = inner  <br>
(  <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TelcoTable  <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;| project-rename T2CallRecTime = CallRecTime, T2SwitchNum = SwitchNum,T2CallingNum = CallingNum, T2CallingIMSI = CallingIMSI, T2CalledNum = CalledNum, T2CalledIMSI = CalledIMSI  <br>
)  <br>
on $left.CalledIMSI == $right.T2CalledIMSI  <br>
| where datetime_diff('second', CallRecTime, T2CallRecTime) between (1 .. 5)  <br>
and SwitchNum != T2SwitchNum  <br>
| summarize count() by CallRecTime=bin(CallRecTime, 1m)  <br>

* **기본 쿼리** : 그래픽 출력 <br>
[예시] <br>
위의 '조건 조회 #3'에 아래 render 코드 추가하고 실행 <br>
| render timechart
***

<br>

## (2) Azure Data Explorer에서 데이터 쿼리하기 및 Power BI를 사용하여 데이터 시각화하기

### 1. [Azure Data Explore 클러스터 생성하기](https://docs.microsoft.com/ko-kr/azure/data-explorer/create-cluster-database-portal)

### 2. [Azure Data Explor에서 대상 테이블 만들기](https://docs.microsoft.com/ko-kr/azure/data-explorer/ingest-data-event-hub#create-a-target-table-in-azure-data-explorer)

### 3. [Azure Data Explore 애플리케이션에 로그인하기하고 생성한 클러스터 생성하기](https://docs.microsoft.com/ko-kr/azure/data-explorer/web-query-data#sign-in-to-the-application)

### 4. [쿼리 실행해 보기](https://docs.microsoft.com/ko-kr/azure/data-explorer/web-query-data#run-queries)

### 5. [Power BI용 Azure Data Explorer 커넥터를 사용하여 데이터 시각화](https://docs.microsoft.com/ko-kr/azure/data-explorer/power-bi-connector)

### 6. [Power BI에서 가져온 쿼리를 사용하여 데이터 시각화](https://docs.microsoft.com/ko-kr/azure/data-explorer/power-bi-imported-query)

### 7. [Azure 데이터 탐색기에서 시계열 분석](https://docs.microsoft.com/ko-kr/azure/data-explorer/time-series-analysis)