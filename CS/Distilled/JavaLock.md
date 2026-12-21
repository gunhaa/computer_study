# Java Lock

> JVM 모니터 락의 단순성 vs aqs기반 jdk concurrent 패키지의 확장성 트레이드 오프(커스터마이징 가능성)

## 3줄 요약

- java lock은 크게 JVM이 관리하는 객체 자체의 monitor lock, jdk의 concurrent 패키지(Reentrant lock 등)로 구성된다
- monitor lock과 concurrent 패키지의 차이는 공정성 조정, 대기 집합의 커스텀 가능 여부, 인터럽트 가능여부, 대기 타임 아웃 선택, aqs를 상속한 추가적인 커스터마이징 가능 여부가 있다
- jdk concurrent 패키지의 lock은 맨 밑바닥에는 LockSupport 클래스를 이용해 스레드를 관리하며, aqs가 관리하는 CLH 큐를 사용해 대기열을 관리한다(Sync는 AQS를 상속해 이 큐를 활용해 락 동작을 구현한다)

## 요약

> https://gunhaa.github.io/java_lock/

- java의 monitor lock은 intrinsic lock이며, jvm이 관리한다
  - 객체 헤더의 bit flag를 통해 관리하며 락 경합/wait()등의 호출 시, inflating이 일어나 C++ native로 전환된다
  - 처음에는 spin lock을 시도하며, 일정 시간 이상 권한을 획득하지 못 할 경우 _cxq로 이동한다
  - _cxq, _EntryList, _WaitSet로 구성되어있다
    - _cxq, _EntryList는 BLOCKED대기 상태를 가진다
    - _cxq는 락이 사용중일떄 이동하는 큐이며, CAS를 사용해 스택으로 쌓는다
    - _EntryList에서 순차적으로 락이 허용되며, 비어있을 경우 _cxq에서 통째로 가져온다
    - _WaitSet은 명시적으로 wait()을 할 경우 이동되는 집합이며, 깨우지 않는다면 영원히 깨어나지않는다(java의 thread는 klt를 사용하기에, 깨우지 않더라도 _WaitSet에서 spurious wake up이 가능하다)
    - _cxq, _EntryList를 제외하고는 모두 대기 중에는 TIMED_WAITING/WAITING 상태를 가진다
- concurrent 패키지는 jdk에서 기본적으로 제공되는 라이브러리이다
  - 가장 근본적인 뿌리는 LockSupport 클래스가 사용된다
  - aqs는 템플릿 메서드(acquire, acquireShared, acquireInterruptibly, tryAcquireNanos 등으로 큐 대기/블로킹/해제 흐름을 관리)를 사용해 CLH 큐의 대기/블로킹/해제 흐름을 관리하며, Sync 클래스는 tryAcquire, tryAcquireShared 같은 내부 훅 메서드를 오버라이딩해 aqs를 다룬다
    - 주된 메서드는 acquire()[exclusive], acquireShared()[share]이다
    - 공유 불가능한 구현체(ReentrantLock)는 acquire(), 공유 가능한 구현체(Semaphore, CountDownLatch)는 acquireShared()의 구현을 사용하는 방식으로 구현되어 있다
  - 이 커스터마이징 구조로 인해 monitor lock과 다르게 인터럽트, 공정성, 추가적인 대기 큐 등의 추가 커스터마이징이 되어있는 클래스들을 사용할 수 있다