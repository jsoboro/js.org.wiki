* VM과 Container의 차이
  * VM: 하드웨어 가상화
  * Container: OS 레벨의 가상화
  * https://bcho.tistory.com/805?category=731548

* 하이퍼바이져란 그리고 그 종류는?
  * 호스트 OS에서 다수의 게스트 OS를 돌리기 위한 플랫폼, 대표적으로 VMWare, VirtualBox.
  * Full Virtualization / Para Virtualization 
    * https://blog.naver.com/alice_k106/220218878967
    * http://blog.naver.com/complusblog/220990379931
  * https://blog.naver.com/tommybee/221141977081

* 만약 VM에 swap이 많이 발생하고 있다면 어떻게 조치를 취할 것인지
  * https://12bme.tistory.com/536
  * 결국 swap 영역의 사용이 문제가 되는 이유는 불필요한 I/O를 일으켜서 시스템의 성능 저하를 일으키기도 하지만 그보다는 메모리가 현재의 워크로드를 수용하기에 부족하다는 것을 알 수 있기 때문이다. 캐시 영역 등을 비워도 요구하는 메모리의 양을 확보할 수 없기 때문에 다른 프로세스에서 사용하는 영역을 swap 영역으로 빼고 그 영역을 사용하는 상황이 된다.
    * 메모리 사용량이 선형적으로 증가할 경우, 메모리 누수 의심: 메모리 해제가 제대로 되는지 확인 필요. 
    * 순간적으로 메모리 사용 급증으로 swap 사용: 메모리 최대치 계산하여 메모리 증설하거나, swap으로 방어. 

* Infra를 모니터링 할수 있는 방법과 도구
  * Dynatrace, Appdynamics 와 같은 관제 도구 사용. 
  * Infra를 모니터링하는 Agent가 업데이트 되면 어떻게 배포할것인가: 최초 설치시에는 root 권한을 가진 계정으로 터미널 접속하여 커맨드 실행으로 설치, 이후 업데이트 과정은 툴이 제공. 

* **Linux 서버가 부팅이 되지 않는 경우 해결 방안**
  * 파일시스템 손상시 부팅 안될경우가 가장 흔하며, Repair file system mode 로 진입하여 파일 시스템 점검 및 recovery. 
  * 복구 모드(Rescue mode) 이용. 

* deadlock에 대한 설명
  * https://blog.naver.com/hirit808/221790851401
  * 하지만 어느 한 자원을 가지면서도 나머지 자원은 다른 프로세스가 이용하고 있어 대기해야 할 수도 있는데, 이러한 대기 현상이 다른 프로세스들에게도 줄줄이 일어나면 결국 전체가 마비되는 교착상태(Deadlock)가 발생한다.
  * 교착상태 필요조건
    * 상호배타(Mutual Exclusion)
    * 보유 및 대기(Hold and Wait)
    * 비선점(No Preemption)
    * 환형대기(Circular Wait)
  * Prevention 예방적 접근은 한계가 있다. 
  * 회피(Avoidance): 회피는 교착상태를 조금 다른 관점으로 해석하며, 교착상태는 운영체제의 잘못된 자원 분배로 인해 발생한다고 생각한다. 따라서 교착상태가 발생하지 않도록 운영체제는 자원의 ​안전한 할당(Safe Allocation)에 신경써야 한다.
  * 검출 및 복구(Detection & Recovery): 실제로 교착상태가 일어날 확률은 희박하기에, 교착상태가 일어나는 것을 허용한다. 대신 주기적으로 프로세스를 검사해 교착상태인지 확인하며, 교착상태일 시 복구를 진행한다.
  * 무시(Don't Care): 실제로 교착상태가 일어날 확률은 희박하기에, 교착상태에 대비하지 않고 무시한다. 만약 교착상태가 발생한다면 시스템 재시동으로 해결한다.

* GRUB(부트로더) 수행전 부트 로그는 어디에 기록되는지  
  * ROM-BIOS > /var/log/dmesg
 
* 해당 로그나 커널덤프를 어디에서 확인할 수 있는지 