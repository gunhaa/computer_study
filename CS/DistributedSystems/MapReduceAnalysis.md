# MapReduce 코드 분석

- `mrsequencial.go`는 `/mrapps/wc.go` 혹은 `/src/mrapps/indexer.go`를 plugin(.so)로 사용해(map/reduce interface) 단일 프로세스로 MapReduce 프로그램을 실행한다
- `mrcoordinator.go`는 `/mrapps/wc.go` 혹은 `/src/mrapps/indexer.go`를 plugin(.so)로 사용해(map/reduce interface) 단일 프로세스로 MapReduce 프로그램을 실행한다
  - `mrcoordinator.go`는 `/mr/coordinator.go(구현 필요)`를 사용해 coordinator를 단일 프로세스를 실행시킨다
  - `mrworker.go`는 `/mr/worker.go(구현 필요)`, `/mr/rpc.go(구현 필요)`를 사용해 MapReduce를 실행시킨다(예제용 CallExample() 사용)

## 과제 분석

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

### 구현해야 할 클래스

- `coordinator.go의 MakeCoordinator()`
- `coordinator.go의 Done()`
- `worker.go의 Worker()`
- `rpc.go`
- 이외의 다른 클래스가 수정되면 안된다