# MapReduce 코드 분석

- `mrsequencial.go`는 `/mrapps/wc.go` 혹은 `/src/mrapps/indexer.go`를 plugin(.so)로 사용해(map/reduce interface) 단일 프로세스로 MapReduce 프로그램을 실행한다
- `mrcoordinator.go`는 `/mrapps/wc.go` 혹은 `/src/mrapps/indexer.go`를 plugin(.so)로 사용해(map/reduce interface) 단일 프로세스로 MapReduce 프로그램을 실행한다
  - `mrcoordinator.go`는 `/mr/coordinator.go(구현 필요)`를 사용해 coordinator를 단일 프로세스를 실행시킨다
  - `mrworker.go`는 `/mr/worker.go(구현 필요)`, `/mr/rpc.go(구현 필요)`를 사용해 MapReduce를 실행시킨다(예제용 CallExample() 사용)

## 할일

- `coordinator.go의 Done()`
- `coordinator.go의 MakeCoordinator()`
- `worker.go의 Worker()`
- 순회는 iterator 패턴으로 파일을 cursor로 이동한다
- 