# Go - RPC and threads

## Go

> lab에서 Go를 사용하기 위한 설명

- 왜 하필 Go 인가?(다른 프로그래밍 언어를 선택할 수도 있는데?(Java, C#, Python 등))
  - Go는 편리한 RPC 호출을 위한 패키지를 제공하기 때문이다(별것 아닌 것 같아 보여도 굉장히 중요하다)
  - GC가 있어서 메모리에 관련된 버그가 없고(덜하다), 타입 안전하다
  - thread와 synchronize가 편리하다
  - c++같은 경우 thread를 이용해 공유 자원을 처리하면 마지막으로 사용한 thread에서 공유 자원의 해제를 해야하는데 이 것이 매우 복잡하고 번거로운데, 이를 하지 않게 해주는 것이 가장 큰 장점이다
    - wc/RAII을 이용해 free를 진행해야 하는데 이것이 매우 번거롭다
  - 언어가 단순하다
- `-race` 설정을 통해 race condition의 문제를 컴파일 단계에서 확인할 수 있다
  - race condition 탐지는 완벽하지 않다
    - 문제가 있는 코드를 실행하지 않는다면 문제가 되는 부분을 찾지 못한다
    - race 탐지기는 소스를 보는 것이 아니고 실행되는 동안 무슨 일이 일어났는지를 지켜보는 기능이다
    - race 탐지기가 제대로 실행되기 위해서는 코드를 모두 실행시키는 테스트 코드가 반드시 필요하다

## Threads

- Thread를 중요하게 다루는 이유
  - thread가 동시성을 관리하는데 사용되는 핵심 도구이기 때문
  - 분산 프로그래밍에서는 하나의 프로그램이 여러 컴퓨터와 통신해야하는 일이 많기 떄문에 동시성이 특히 중요하다
    - 여러 클라이언트와 통신하여 작업 중일 경우 이를 나타낼 방법이 필요하다
- Go에서는 이것을 goroutine이라고 부른다
  - 하지만 근본적으로는 thread와 완전히 동일한 개념이다

### thread란?

- thread가 없을 경우 하나의 실행흐름 밖에 존재할 수 없다
  - 하나의 프로그램 카운터, 레지스터 그리고 현재 실행 상태를 나타내는 스택이 하나만 존재할 수 있다
- Go에서는 thread를 여러개 가질 수 있으며 이 여러개의 흐름을 통해 프로그램의 서로 다른 부분을 동시에 실행시킬 수 있다
  - 기술적으로 같은 주소 공간에서 실행되기 때문에 각 thread의 stack은 메모리주소만 알면 서로의 데이터를 사용할 수 있다(하지만 그래선 안된다)
- main에서의 실행도 goroutine에 포함된다

### thread가 중요한 이유/사용해 달성 가능한 것

- I/O concurrency
  - thread가 우리에게 제공하는 이점 중 하나이다
    - e.g.각 스레드가 각자 disk read/write, network rpc들을 실행 후 응답 대기
- CPU parallelism
  - 멀티코어 기기를 사용할떄 CPU 자원을 모두 활용하기 위한 방법
  - Go로 멀티스레드 프로그램을 작성하면 물리적 기기의 코어 수 한도내에서 스레드가 실제로 병렬로 실행된다
- convenience
  - main 실행흐름과 상관없이 주기적으로 무언가를 진행할 경우(e.g.주기적으로 ping후 1초 sleep)

### multi thread programming vs async programming

- async programming는 event-driven과 동일하게 이야기되며, 주로 single thread와 single loop를 가진 상태로 event를 기다린다
  - I/O concurrency는 얻을 수 있지만 CPU parallism은 얻을 수 없다
  - 대형 서버 머신의 32core를 사용하는 서버를 작성 중이라면, 하나 이상의 코어를 사용하기에 그리 자연스러운 방법은 아니다
  - 대신 thread기반보다 비용이 적다
    - thread의 stack은 1kb-8kb사이이고, 적다면 문제가 안되지만 많은 경우 문제가 될 수 있다(+context switching)
      - e.g. 백만명이 동시접속하는 서버이고, 각 백만명에 대한 상태를 조금씩 유지해야하는 상황이라면 상당한 비용이 든다
- 가장 효율적인 해결책 중 하나는 대략 core 갯수만큼의 event loop를 통해 I/O concurrency와 CPU parellelism을 달성하는 것이다
- Q) 그럼 javascript는 multi core의 활용이 불가능한가?
  - A: javascript에 대해 잘 모르지만, 구현에 따라 다를 것이다
    - 이렇게 computer에 대해 잘아는 교수도 javascript에 대해서는 알지 못한다
    - 자기만의 뾰족한 분야를 더 뾰족하게 다루는 것이 맞다

### process vs thread

- unix system에서 process는 실행중인 단일 프로그램을 의미하며, 하나의 주소 공간과 하나의 메모리 영역을 가진다
  - process안에는 여러 개의 thread를 가질 수 있다
- Go process를 실행하면, 하나의 unix process와 하나의 메모리영역이 생성된다
  - go process가 goroutine을 실행하면 그들은 하나의 process에 자리잡는다
- 역사적으로 운영체제는 process라는 거대한 상자를 제공해왔고, 이것은 운영체제에 의해 구현된다
  - 운영체제는 process 내부에서 무슨일이 일어나는 관여하지 않는다
  - process을 하나이상 실행할때 운영체제는 process를 분리한다
    - 그들은 서로의 memory를 볼 수 없다
    - 하나의 process 내에서는 thread들이 메모리를 공유하고 채널로 동기화하면서 mutex등을 사용할 수 있지만 process간에는 아무런 상호 작용이 없다

### Context Switching and Scheduling

Go의 실행 흐름

1. 운영체제가 스케줄링 알고리즘을 통해 thread(흐름)을 가진 process를 선택한다
2. Go의 자체적인 스케줄링 알고리즘을 통해 실행할 goroutine을 선택해 실행한다

### Challenges of shared data

- thread의 장점
  - 각 스레드에 대한 코드를 순차 프로그램처럼 작성할 수 있기 때문이다
  - 그들이 메모리를 공유한다는 것이다
- 메모리를 공유할 수 있다는 것은 엄청난 장점이지만, 이 메모리 공유 때문에 버그가 발생하기도 매우 쉽다

### lock strategies and deadlock

- thread의 가장 큰 문제인 race를 해결하기 위한 방법이 lock이다
- lock을 자료구조 내부로 이동시킬 것인가? 외부에 둘 것인가?
  - map을 구현하는 경우 잠금을 내부적으로 처리해 각 메서드가 잠금을 획득하는 책임을 지게해 사용자는 모르게하는 것은 꽤나 합리적이다
    - 이게 문제가 되는 지점은 
      1. 프로그래머가 락 오버헤드에 불만을 가짐 
      2. 데이터 구조간에 의존성이 존재한다면, 데이터가 서로를 사용하기 위해 deadlock이 발생할 수 있다(락 획득 순서 규약이 필수적)
    - 잠금을 내부로 숨기는 것은 좋은 생각이지만, 항상 좋은 것은 아니다
- 가장 좋은 두 가지 전략이 존재한다
  1. 데이터에 한 번에 하나의 thread의 접근만을 허용한다
  2. 코드를 수정하여 데이터를 공유하지 않게 만드는 것(복잡성이 줄어들어 best)

### Go Coordination 

- Go의 coordination(thread 관리)
  - channel: 한 thread에서 데이터를 전송하고 기다리는 것과 관련이 있다
  - sync.Cond: 특정 스레드를 주기적으로 깨워야할떄 아주 유용하며, 상대가 나를 기다리고 있다면 신호를 보내 일을 시작할 수 있다
  - waitGroup: goroutine 갯수를 알고있을때 그것들을 실행하고 모두 끝날 때까지 대기하고 있기 좋다

### deadlock

- 일반적으로 마주하는 문제로 thread 1와 thread2 서로를 작업이 끝나기를 영원히 대기하는 상황
- 프로그램이 멈춘 것 처럼 보이고 아무일도 일어나지 않는다

### web crawler

- web crawler의 기본 동작은 하나의 페이지에 접근 후, 그 페이지의 모든 URL를 가져온 후 그 URL를 타고 들어가서 해당 페이지의 URL을 가져와 웹 상의 모든 page를 가져올떄 까지 반복하는 것이 목적이다
  - 웹페이지와 URL의 그래프는 순환구조를 띈다
  - 즉, 주의하지 않으면 이미 가져온 페이지라는 것을 알 수 없어 무한히 반복하며 crawler는 작업을 끝내지 못하게 된다
  - 실제 웹 페이지들의 순환 그래프에서 트리 형태의 부분집합을 찾는 것으로 페이지를 두번 가져오는 문제를 해결할 수 있다
- 가장 어려운 부분은 concurrency 방식을 채택했을 경우 crawling이 끝나는 시점을 아는 것이다