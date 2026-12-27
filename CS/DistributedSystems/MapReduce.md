# MapReduce

> paper: https://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf

> lab: https://pdos.csail.mit.edu/6.824/labs/lab-mr.html

> git: https://github.com/gunhaa/map_reduce

- 6.824 distributed systems 강의의 lab1 map_reduce 실습

## 핵심

- 구글에서 대용량 데이터를 병렬처리 하기 위한 논문으로써, 수 천대의 컴퓨팅 자원을 낭비없이 쓰기위한 방법론
  - 특정 노드의 문제 발생시 해결, 노드 간의 네트워크 대역폭 문제, 머신 내부의 동시성/전체 네트워크의 동시성 모두를 다뤄야한다

## Map, Reduce

- 대규모 분산 클러스터에서 복잡한 병렬 계산을 개발자가 직접 신경 쓰지 않고, 단순한 두 개의 함수(Map과 Reduce)만 구현하여 처리할 수 있도록 추상화한 것
  - map: 입력 데이터를 받아서 (Key, Value) 형태의 중간 데이터로 변환
    - e.g. 문서들을 읽어 단어별 카운트를 추출
  - reduce: 동일한 키(Key)를 가진 데이터들을 모아서 공통된 연산을 수행하고 최종 결과를 도출
    - e.g. 같은 단어끼리 모두 더해 최종 빈도수 계산

### 구현시 기대 동작

```plaintext
1. 사용자 프로그램 내의 MapReduce 라이브러리가 먼저 입력 파일을 보통 조각당 16MB~64MB 크기의 M개 조각으로 분할한다. 그 다음 클러스터의 여러 머신에서 프로그램의 복사본을 다수 기동한다.

2. 프로그램 복사본 중 하나는 특별한 역할인 master(coordinator) 가 된다. 나머지는 마스터로부터 작업을 할당받는 worker 들이다. 할당할 작업은 M개의 map 태스크와 R개의 reduce 태스크다. 마스터는 idle worker를 골라 각각에 map 태스크나 reduce 태스크를 할당한다.

3. map 태스크를 할당받은 워커는 해당 입력 스플릿의 내용을 읽는다. 입력 데이터에서 키/값 쌍을 파싱해 사용자 정의 Map 함수에 각 쌍을 전달한다. Map 함수가 생성한 중간 키/값 쌍은 메모리에 버퍼링된다.

4. 주기적으로 버퍼링된 쌍들은 파티셔닝 함수에 의해 R개의 영역으로 나뉘어 로컬 디스크에 기록된다. 로컬 디스크에 저장된 이 버퍼 쌍들의 위치는 마스터로 전달되며, master(coordinator)는 이 위치를 reduce worker들에게 전달할 책임을 진다.

5. reduce worker는 master(coordinator)로부터 이 위치 정보를 통지받으면 원격 프로시저 호출(RPC)을 사용해 map 워커들의 로컬 디스크에서 버퍼링된 데이터를 읽는다. 모든 중간 데이터를 다 읽으면, 같은 키가 모두 함께 모이도록 중간 키 기준으로 sort 한다. 보통 서로 다른 여러 키가 같은 reduce 태스크에 매핑되기 때문에 정렬이 필요하다. 중간 데이터가 메모리에 다 들어가지 않을 만큼 크면 external sort를 사용한다.

6. reduce 워커는 정렬된 중간 데이터를 순회하며, 만나는 각 고유 중간 키마다 그 키와 해당하는 중간 값 집합을 사용자의 Reduce 함수에 전달한다. Reduce 함수의 출력은 해당 reduce 파티션의 최종 출력 파일에 append된다.

7. 모든 map 태스크와 reduce 태스크가 완료되면 마스터가 사용자 프로그램을 깨운다. 이 시점에 사용자 프로그램의 MapReduce 호출이 return된다.
```