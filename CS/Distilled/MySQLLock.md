# MySQL Lock

> MySQL RR의 읽기 동시성과 정합성 트레이드오프(read를 위한 스냅샷 읽기[ReadView] vs write를 위한 잠금 읽기+쓰기[next-key lock])

## 3줄 요약

- MySQL의 기본적인 격리수준은 repeatable read이며, reapeatable read를 위해 첫 읽기 시점에 read snapshot을 생성해 일관성 가능한 읽기를 한다(MVCC)
- write 쿼리 혹은 lock이 필요해서 락을 걸 경우, 조건에 따라 그에 맞는 최소한의 락을 걸며, phantom read 방지를 위해 next-key lock(record+gap)을 건다
- primary key는 cluster index(primary 인덱스에 모든 컬럼 포함)의 형태를 가지며, 보조 index 사용 시 보조 index와 PK index에 lock이 잡히고, lock은 predicate(조건)이 아닌 index에 걸린다(없는 키 조건은 인덱스상 해당 위치의 gap/next-key 락, 인덱스 미사용 시 스캔 범위 락)

## 요약

- MySQL은 과거 primary-replica statement를 사용한 전파는 커밋 순으로 전파되어, primary와 replica의 데이터가 일치하지 않는 문제가 발생했고 여기서 발생하는 데이터 불일치 문제를 해결하기 위해 gap lock/next-key lock을 주요 해결 방법으로 구성하였다
- repeatable read에서 잠금 읽기나 쓰기 시 next-key/gap Lock이 발생하며, 범위 조건(>, <, BETWEEN 등), non-unique index, index 미사용 풀 스캔 등에서 락 범위가 넓어져 데드락이나 경합이 쉽게 생긴다(필요 시 조건,범위 축소/READ COMMITTED 변경 검토)
- gap lock끼리는 서로 호환되어 동시에 같은 영역을 잡을 수 있으며, 대신 insert intention lock을 막기 때문에 insert를 실행해 락을 획득하려는 시점에 문제가 되어 dead lock이 발생할 수 있다
- 락이 하나의 row에 걸려 락이 serial하게 진행되면(hot row), 하나의 row 처리량이 그대로 병목이 되어 다른 해법이 필요하다(row sharding, 데이터 구조 변경으로 lock 제거, 데이터 정합성을 희생해 다른 저장소 사용 등)