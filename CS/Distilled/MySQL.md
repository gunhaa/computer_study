# MySQL 

> 엔진 분리/스레드로 유연성과 처리량을 얻는 대신, 2PC 조율과 장애 격리 비용을 감수하고, 여기에 flush 설정으로 쓰기 속도와 데이터 내구성/정합성을 조절하는 트레이드 오프

## 3줄 요약

- MySQL의 커넥션은 process가 아닌 thread로 구현되어 있으며, percona/enterprise 버전을 사용하면 thread pool을 사용할 수 있다
- MySQL은 MySQL server/ storage engine 두개의 레이어로 나뉘며, server 레이어는 쿼리 분석/최적화를 담당하고, storage engine 레이어는 저장된 파일시스템에서 데이터를 가져오는 것과 락 관리등을 담당한다
- 데이터 변경시 storage engine 레이어에서 buffer pool의 결과를 검색한 뒤(없으면 디스크에서 검색해 적재), undo log를 생성 후(flush는 os의 스케줄링에 따라) buffer pool의 결과를 dirty page로 변경한 뒤, (redo log를 wal 방식으로 작성 후 prepare flush -> binlog를 작성 후 flush -> redo commit flush) 두 작업을 2PC commit으로 실행해 변경을 확정한다

## 요약

- postgres는 mysql과 다르게 connection이 process로 구현되어 장애가 격리된다
- mysql은 다양한 종류의 성질이 다른 thread를 사용해 mysqld를 관리한다
  - purge thread를 통해 정리를, handler 객체 들을 통해 server와 storage의 통신 등을 수행한다
- redo log는 circular buffer로 flush가 안된 상태에서 redo log가 먼저 찬다면 checkpoint를 생성을 위한 flush 진행 후 쓰기 지연이 발생해, redo log 크기 설정은 성능에 직결된다
- undo log는 완료되지 못한 트랜잭션이 있다면 purge thread를 통한 제거가 진행되지 않아 문제가 생길 수 있다
- 두 레이어의 분리로 인해 MySQL은 이전 MyISAM engine에서 innoDB engine으로 의존성을 쉽게 분리해 교체가 가능했다
- server 레이어에서 논리적인 변화(binlog)를 기록하고 storage engine 레이어에서는 물리적인 변화(redo log)를 따로 기록하기 위해 2pc commit 구조가 강제되게 되었다
- 데이터 정합성을 위해 기본 설정들은 undo-redo-binlog 기록이 disk flush가 이루어져야 전부 적용되지만, 데이터 정합성보다 속도가 중요한 상황이나 binlog가 필요없는 상황 등 특수 상황에서는 설정을 바꿔 최적화 할 수 있다