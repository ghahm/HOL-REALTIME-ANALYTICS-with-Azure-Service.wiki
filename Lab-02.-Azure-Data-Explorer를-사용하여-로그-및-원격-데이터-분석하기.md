# < HOL 시나리오 >
![](https://github.com/ghahm/HOL-REALTIME-ANALYTICS-with-Azure-Service/blob/master/Real-Time%20Analytics2.jpg)
## (1) Event Hub에서 Azure Data Explorer(ADE)로 데이터 수집

### 1. [Azure 데이터 탐색기에서 대상 테이블 만들기](https://docs.microsoft.com/ko-kr/azure/data-explorer/ingest-data-event-hub#create-a-target-table-in-azure-data-explorer)
* Lab 01에서 생성한 Event Hub를 사용
* 테이블 생성 쿼리 : .create table fraudulentcalls (windowend: datetime, fraudulentcalls : int)
* Event Hub에 연결하기 : 해당 DB 메뉴 중 Data ingestion
***
<br>
<br>
<br>

## (2) Azure Data Explorer에서 데이터 쿼리하기 및 Power BI를 사용하여 데이터 시각화하기

### 1. [Azure Data Explore 클러스터 생성하기](https://docs.microsoft.com/ko-kr/azure/data-explorer/create-cluster-database-portal)
***

### 2. [Azure Data Explor에서 대상 테이블 만들기](https://docs.microsoft.com/ko-kr/azure/data-explorer/ingest-data-event-hub#create-a-target-table-in-azure-data-explorer)
***

### 3. [Azure Data Explore 애플리케이션에 로그인하기하고 생성한 클러스터 생성하기](https://docs.microsoft.com/ko-kr/azure/data-explorer/web-query-data#sign-in-to-the-application)
***

### 4. [쿼리 실행해 보기](https://docs.microsoft.com/ko-kr/azure/data-explorer/web-query-data#run-queries)
***

### 5. [Power BI용 Azure Data Explorer 커넥터를 사용하여 데이터 시각화](https://docs.microsoft.com/ko-kr/azure/data-explorer/power-bi-connector)
***

### 6. [Power BI에서 가져온 쿼리를 사용하여 데이터 시각화](https://docs.microsoft.com/ko-kr/azure/data-explorer/power-bi-imported-query)
***

### 7. [Azure 데이터 탐색기에서 시계열 분석](https://docs.microsoft.com/ko-kr/azure/data-explorer/time-series-analysis)
***