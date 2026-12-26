# MapReduce 코드 분석

- `mrsequencial.go`는 `/mrapps/wc.go` 혹은 `/src/mrapps/indexer.go`를 plugin(.so)로 사용해(map/reduce interface) 단일 프로세스로 MapReduce 프로그램을 실행한다
- `mrcoordinator.go`는 `/mrapps/wc.go` 혹은 `/src/mrapps/indexer.go`를 plugin(.so)로 사용해(map/reduce interface) 단일 프로세스로 MapReduce 프로그램을 실행한다
  - `mrcoordinator.go`는 `/mr/coordinator.go(구현 필요)`를 사용해 coordinator를 단일 프로세스를 실행시킨다
  - `mrworker.go`는 `/mr/worker.go(구현 필요)`, `/mr/rpc.go(구현 필요)`를 사용해 MapReduce를 실행시킨다(예제용 CallExample() 사용)

## 할일

- Go의 동시성 모델 정리
- 구현해야할 각 함수의 명세 정리