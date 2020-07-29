* **RDBMS/NoSQL**
  * Structured / Relational Data 여부
  * NoSQL 종류: Key-Value(Redis), Column, Document(MongoDB), Graph, Time-series(Prometheus, InfluxDB), Searchengine(Elasticsearch)

* **DB 가용성에 대해서** 설명

* RAC가 무엇인가?
  * https://seandb.tistory.com/entry/RAC%EC%9D%98-%EA%B0%9C%EB%85%90
    * Single Server: SPOF(Single Point Of Failure)
    * HA: Active-Standby (Oracle DataGuard 방식)
    * OPS(Oracle Parallel Server): Active-Active, RAC Ping 문제점(Storage 거치고 Instance#2에서 조회 가능)
    * RAC(Real Application Cluster): Cache Fusion 기능(Storage 거치지않고 Instance로 가지고 올수 있고, 이로써 RAC Ping 문제점 해결), InterConnect 가 있어서 가능. 
  * https://byline.network/2019/04/18-53/
    * 아쉽게도 AWS에서는 Oracle RAC 구성은 어려우나, 삼성에서 AWS 이전시 Oracle -> Postgre DB로 옮기면서 Shared Storage를 이용하여 자체 RAC 구성한 사례를 들었습니다. 


* OLAP, OLTP 개념

* DB 캐시 서버(왜 캐시를 사용하는지)
  * Memcached, Redis 등이 있음. AWS 완전 관리형 Redis DB 캐시 서버 이용 가능하다고 알고 있습니다. 
  * 캐시는 어플리케이션 별 여러 유스 케이스 존재. 아키텍처 적으로 필요성을 설명하자면, 여러 분산 서버 간의 캐시 데이터의 동기화를 위한 솔루션이라고 생각. 

## ETL과 EAI 차이? 
* https://bcho.tistory.com/334 
* ETL은, Extraction, Transformation, Loading Data Tool. 
  * ONE 에서는 IBM DataStage 사용. Dataware house나 BI와 같이 좀 덜 Mission Critical한 데이타에 사용되고, Batch등의 대량 전송에 사용함. 주로 DB 위주의 접근, 송수신 인터페이스에 대한 방향성이 있음 
* EAI는, Enterprise Application Integration Tool. 
  * 애플리케이션간의 Integration이고, 단건이나 수건의 데이타에 대한 실시간 조회용 분산 트렌젝션(XA)가 중요한 요건으로 작용함. 양방향성을 띰
* iPaaS는, Integration Platform as a Service. https://www.dataversity.net/use-ipaas-versus-etl/  
* 그외, ESB(Enterprise Service Bus)
* https://velog.io/@eeeclipse/%EC%9E%90%EC%82%B0%EA%B4%80%EB%A6%AC%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%A0%88%EC%9D%B4%ED%81%AC-%EA%B5%AC%EC%B6%95%EA%B8%B0-001  

## Hadoop / 빅데이터
* 하둡의 가장 큰 특징: HDFS 와 Map-Reduce
* **Hadoop의 Map-Reduce 방식**
* https://blog.naver.com/sohyunst?Redirect=Log&logNo=221617253997
* https://blog.naver.com/jinty/221739140271