* VM과 Container의 차이
  * VM: 하드웨어 가상화
  * Container: OS 레벨의 가상화
  * https://bcho.tistory.com/805?category=731548

* 하이퍼바이져란 그리고 그 종류는?
  * 호스트 OS에서 다수의 게스트 OS를 돌리기 위한 플랫폼, 대표적으로 VMWare, VirtualBox.
  * Full Virtualization / Paravirtualization 
  * https://blog.naver.com/tommybee/221141977081

* 만약 VM에 swap이 많이 발생하고 있다면 어떻게 조치를 취할 것인지
  * https://12bme.tistory.com/536
  * 결국 swap 영역의 사용이 문제가 되는 이유는 불필요한 I/O를 일으켜서 시스템의 성능 저하를 일으키기도 하지만 그보다는 메모리가 현재의 워크로드를 수용하기에 부족하다는 것을 알 수 있기 때문이다. 캐시 영역 등을 비워도 요구하는 메모리의 양을 확보할 수 없기 때문에 다른 프로세스에서 사용하는 영역을 swap 영역으로 빼고 그 영역을 사용하는 상황이 된다.
    * 메모리 사용량이 선형적으로 증가할 경우, 메모리 누수 의심: 메모리 해제가 제대로 되는지 확인 필요. 
    * 순간적으로 메모리 사용 급증으로 swap 사용: 메모리 최대치 계산하여 메모리 증설하거나, swap으로 방어. 

* Infra를 모니터링 할수 있는 방법과 도구
  * Zenius 와 같은 관제 도구 사용. 
* Infra를 모니터링하는 Agent가 업데이트 되면 어떻게 배포할것인가

* **Linux 서버가 부팅이 되지 않는 경우 해결 방안**
  * 파일시스템 손상시 부팅 안될경우가 가장 흔하며, Repair file system mode 로 진입하여 파일 시스템 점검 및 recovery. 
  * 복구 모드(Rescue mode) 이용. 


* GRUB(부트로더) 수행전 부트 로그는 어디에 기록되는지  
  * ROM-BIOS > /var/log/dmesg
 
* 해당 로그나 커널덤프를 어디에서 확인할 수 있는지 