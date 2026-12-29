# MapReduce lab 분석

- 스켈레톤 코드가 있고 구현에 대한 구구절절한 설명이 없어서 예외처리와 상세 정책은 구현자가 트레이드 오프를 생각해 구현해야한다
- `mrsequencial.go`는 `/mrapps/wc.go` 혹은 `/src/mrapps/indexer.go`를 plugin(.so)로 사용해(map/reduce interface) 단일 프로세스로 MapReduce 프로그램을 실행한다
- `mrcoordinator.go`는 `/mrapps/wc.go` 혹은 `/src/mrapps/indexer.go`를 plugin(.so)로 사용해(map/reduce interface) 단일 프로세스로 MapReduce 프로그램을 실행한다
  - `mrcoordinator.go`는 `/mr/coordinator.go(구현 필요)`를 사용해 coordinator를 단일 프로세스를 실행시킨다
  - `mrworker.go`는 `/mr/worker.go(구현 필요)`, `/mr/rpc.go(구현 필요)`를 사용해 MapReduce를 실행시킨다(예제용 CallExample() 사용)
- fault tolerance/resilence
  - worker는 ping을 통해 x초간 응답이 없으면 장애로 간주
    - 장애가 발생한 worker의 map/reduce task는 idle로 돌려져 다른 worker에서 스케줄링 가능해진다(재실행)
  - coordinator에 문제가 생길 경우, 클라이언트의 재시도로 처리한다(SPOF)
- availability
  - 별도의 coordinator HA는 없고, 작업이 지연될시 worker의 backup execution이 availability 저하를 완화한다
- consistency
  - map/reduce는 fp의 특성을 가지고 있어 언제나 같은 입력에 같은 출력을 가지는 결정적 함수라는 전제가 있긴하지만, 작업에 따라 결정적이 아닐수도 있다
  - 임시 파일에서 원자적 rename/중복 폐기는 재시도/중복 실행이 발생해도 부분 쓰기나 충돌 없이 최종 상태를 하나로 확정하기 위해 필요하다(비결정적 map/reduce여도 최종 결과가 한개이기 위한 원자적 커밋 방식)

## mapReduce lab 구현 계획

- 테스트를 통과시키는게 목적이므로, 테스트를 분석한 후 이를 통과시키기 위한 구현을 만들어야한다
  - `mrsequential.go`의 코드가 순차 실행을 통한 golden test이며, 이를 로직을 이용해 `mrcoordinator.go/mrworker.go` 테스트를 통과시키는게 목적이다
- 순회는 iterator 패턴으로 파일을 cursor로 이동 시켜야한다
- map의 결과는 실행 인스턴스의 local에 저장, reduce의 경우 원래는 파일을 gfs같은 공유 파일 시스템에 저장시켜야하지만 local에 똑같이 저장시킨다
  - 즉, 구현에서도(같은 디스크에 쓰지만) map을 진행한 worker에서 reduce worker가 remote read하는 것으로 구현해야한다
  - 원본 mapReduce는 네트워크 대역폭이 희소자원이기에 local disk를 우선해 사용한다
- worker가 coordinator에 작업을 요청해야한다
- coordinator은 작업의 상태를 idle/in-progress/completed으로 구분해야한다
- p99를 안정시키기 위한 backup execution을 구현해야한다
- map worker가 ("the", "1") 같은 (key, value) 쌍들을 만들고, ihash(파티션함수, `hash("the") % R`)로 어느 reduce worker로 갈지를 결정해야한다
- map worker가 만들어내는 파일은 mr-nMap-nReduce개 만큼 생기게 된다(MxR)
- 파일 이름을 바꾸는 원자적 커밋시 이미 실패한 worker가 되살아나 커밋이 가능하므로 이에 대한 방어를 어떻게 할지 고민해야한다

### 구현해야 할 클래스

- `coordinator.go의 MakeCoordinator()`
- `coordinator.go의 Done()`
- `worker.go의 Worker()`
- `rpc.go`
- 이외의 다른 클래스가 수정되면 안된다