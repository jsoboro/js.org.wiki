## ETL과 EAI 차이? 
* https://bcho.tistory.com/334 
* ETL은, Extraction, Transformation, Loading Data Tool. 
  * ONE 에서는 IBM DataStage 사용. Dataware house나 BI와 같이 좀 덜 Mission Critical한 데이타에 사용되고, Batch등의 대량 전송에 사용함. 주로 DB 위주의 접근, 송수신 인터페이스에 대한 방향성이 있음 
* EAI는, Enterprise Application Integration Tool. 
  * 애플리케이션간의 Integration이고, 단건이나 수건의 데이타에 대한 실시간 조회용 분산 트렌젝션(XA)가 중요한 요건으로 작용함. 양방향성을 띰
* iPaaS는, Integration Platform as a Service. https://www.dataversity.net/use-ipaas-versus-etl/  
* 그외, ESB(Enterprise Service Bus)
* https://velog.io/@eeeclipse/%EC%9E%90%EC%82%B0%EA%B4%80%EB%A6%AC%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%A0%88%EC%9D%B4%ED%81%AC-%EA%B5%AC%EC%B6%95%EA%B8%B0-001  