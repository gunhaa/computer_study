
### 상세 구현 계획

- coordinator은 작업의 상태를 idle/in-progress/completed으로 구분해야한다
  - coordiantor은 worker 작업의 상태를 검증해야하는 책임을 가진다
- Map 입력 파일 읽기, Map과 Reduce 사이의 중간 key/value 정렬, Reduce 결과 저장 등 기본적인 로직은 `mrsequential.go`의 코드를 재사용한다
- coordinator에 사용되는 공유데이터는 lock으로 보호해야한다(worker 관련 동시성 이슈가 있는 핵심 서버)
- coordinator는 worker에게 task 실행 소유권을 일정 시간 lease(TTL)하며, 내부 진행 상황을 직접 알 수 없으므로 lease 만료 여부와 완료 보고만으로 회수/재할당을 판정(lease 만료 후 사용은 fencing, 재시도 중복은 idempotency-key로 걸러내는 redis lock과 원리가 유사하다)
- rpc(map)
  - convention: `mr-X-Y`(X는 map task 번호, Y는 reduce task 번호, 작업 완료된 파일이 해당 이름을 가져야함)로 intermediate file을 만든다
  - 파일 이름을 바꾸는 원자적 커밋시 이미 실패한 worker가 되살아나 문제가 생길 수 있으므로 이에 대한 방어를 어떻게 할지에 대한 정책 결정
    - worker가 완료 보고 시 해당 식별할 수 있는 식별값이 필요, 차후 결정
- rpc(reduce)
  - map을 해야하는 모든 task가 completed 상태까지 대기(`time.Sleep()`) 후 실행되어야 한다
  - `mr-out-Y`의 파일로 수렴시키고, 완료 시 원자적 커밋을 고려해야한다

### 구현해야 할 클래스

- `coordinator.go의 MakeCoordinator()`
- `coordinator.go의 Done()`
- `worker.go의 Worker()`
- `rpc.go`
- 이외의 다른 클래스가 수정되면 안된다