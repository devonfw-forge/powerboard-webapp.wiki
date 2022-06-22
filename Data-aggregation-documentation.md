## Data aggregation documentation<br/>

Data aggregation service is divided into 2 components
* Data processing component
* Data ingestion component


Below is the architecture for the data aggregation service<br/>
In this level we further zoom in to each component to show how it is implemented as code.


* **Data processing component**<br/>
 Data processing service takes data from data aggregator service and data upload service, processes the data and sends it to the ingestion service.<br/>

<img width="654" alt="DataProcessing" src="https://user-images.githubusercontent.com/74342449/174954083-62d6f57a-1c39-4b6b-95b1-828525f674c4.PNG">

***

* **Data ingestion component**<br/>
 Data ingestion service gets processed data from the data processing service and persists that data into the database.
<img width="529" alt="Dataingestion" src="https://user-images.githubusercontent.com/74342449/174954128-14117a41-f46b-4471-a81d-fab1b6c723e2.PNG">

***

