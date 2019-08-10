# < HOL 시나리오 >
## Stream Analytics를 사용하여 전화 통화 데이터 분석 및 Power BI 대시보드에서 결과 시각화 <br><br><br>
![실시간 분석 HOL 아키텍처](https://github.com/ghahm/HOL-REALTIME-ANALYTICS-with-Azure-Service/blob/master/Real-Time%20Analytics.jpg) <br>

[[원본 자료]](https://docs.microsoft.com/ko-kr/azure/stream-analytics/stream-analytics-manage-job#define-a-query-to-analyze-input-data) 를 참고하여 일부 수정 / 추가함
***

### 1. 리소스 그룹 만들기
* 이름 - [개인 Prefix]-ADS-HOL-01

***

### 2. [Azure Event Hub 만들기](https://docs.microsoft.com/ko-kr/azure/stream-analytics/stream-analytics-manage-job#create-an-azure-event-hub)
* <주의> 리전은 일본 동부 (Stream Analytics와의 연계를 위해)
* 주요 설정 #1 : Pricing Tier > Standard Tier로 (아래 Enable Auto-Inflate 옵션 활성화를 위해)
* 주요 설정 #2 :(옵션) Enable Kafka
* 주요 설정 #3 :(옵션) Make this namespace zone redundant
* 주요 설정 #4 :Throughput Units
* 주요 설정 #5 :(옵션) Enable Auto-Inflate
* 주요 설정 #6 :Partition Count
* 주요 설정 #7 :Message Retention
* 주요 설정 #8 :Capture

***

### 3. 이벤트 생성기 애플리케이션 시작
* code 탭에 있는 TelcoGenerator.zip 파일 다운로드
* **telcodatagen.exe.config** 파일을 Text Editor로 열어서 설정 변경하기
* 위의 설정 파일 내 EventHubName 키의 값을 Event Hub 생성할 때 만든 이름으로 설정
* Microsoft.ServiceBus.ConnectionString 키 값을 아래 연결 문자열로 설정 (**Event Hubs Namespace 포탈** 화면 내에서 아래 순서로 화면 이동) <br>
 : Shared access policies 설정 > RootManageSharedAccessKey > **Connection string–primary key (연결 문자열 키값)** 
* 실행 명령어 : telcodatagen.exe 1000 0.2 2 (매개 변수 : [1] 시간당 호출 데이터 레코드 수 / [2] 사기 확률 / [3] 실행 기간(시간))
* 정상적으로 설정하여 실행된 경우, 약 2~3분 후부터 Event Hub 모니터링 차트에서 메시지 수가 증가되는 것을 확인 가능 <br>
 : 메시지 수가 증가되지 않는 경우 대부분 위의 설정값 에러일 가능성이 높음
* [json sample](https://github.com/Azure/azure-stream-analytics/blob/master/Sample%20Data/telco.json)

***

### 4. Stream Analytics 작업 만들기
* (주의) Enable Auto-Inflate 설정을 위해 Standard 이상으로 생성할 것

***

### 5. Stream Analytics 작업 구성 및 쿼리 정의 하기
* Stream Analytics 교육 자료를 참고하여 쿼리 내용 확인
* Stream Analytics Job 시작하기
***

### 6. Stream Analytics 작업을 시작하고 출력을 Power BI로 시각화 하기
* Stream Analytics 작업 쿼리가 정상 처리되면 앞에서 만든 ASAdataset 데이터 세트가 데이터 세트 탭에서 확인 가능
* Power BI에서 대시보드의 카드 타일 만들기
* Power BI에서 대시보드의 꺾은선형 차트 타일 만들기
***

### 7. Stream Analytics 작업 출력 구성 및 시작 - Cosmos DB

* Cosmos DB 생성하기 - [개인 Prefix]cosmosdb
* Cosmos DB 포탈 메뉴 중 Data Explorer에서 Collection 생성하기 (Database ID : TestDB / Collection ID : fraudulentcalls / Partition Key : windowend <주의> Stream Analytics Output의 출력 컬럼이 WindowEnd가 windowend으로 자동 변환되는 듯. WindowEnd으로 할 경우 Stream Analytics Job 에러 발생)

***

### 8. Stream Analytics 작업 출력 구성 및 시작 - Azure SQL Database
* Azure SQL Database - [개인 Prefix]mssqldb
* SQL server에서 Firewall 설정을 위해 Add client IP 수행
* 테이블 생성 쿼리 : CREATE TABLE dbo.fraudulentcalls (
    windowend DATETIME2 PRIMARY KEY,
    fraudulentcalls int
);

***

### 9. Stream Analytics 작업을 시작하고 출력을 Power BI로 시각화 하기
* (1) 작업 입력 구성 : Event Hub
* (2) 작업 출력 구성 : Cosmos DB (Collection name pattern : fraudulentcalls), Azure SQL Database
* (3) 쿼리 정의 및 Job 실행
<br> WITH [alias name] AS (
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; SELECT System.Timestamp AS WindowEnd, COUNT(*) AS FraudulentCalls
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    FROM "CallStream" CS1 TIMESTAMP BY CallRecTime
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    JOIN "CallStream" CS2 TIMESTAMP BY CallRecTime
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    ON CS1.CallingIMSI = CS2.CallingIMSI
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    AND DATEDIFF(ss, CS1, CS2) BETWEEN 1 AND 5
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    WHERE CS1.SwitchNum != CS2.SwitchNum
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    GROUP BY TumblingWindow(Duration(second, 1))
<br>)
<br> SELECT * INTO [Output Name 01] FROM [alias name]
<br> SELECT * INTO [Output Name 02] FROM [alias name]
* (4) Power BI Desktop으로 시각화 하기