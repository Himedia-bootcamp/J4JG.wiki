# Thread Pool의 기본 개념

Thread Pool은 미리 정해진 개수의 스레드를 생성해두고, 작업이 들어올 때마다 스레드를 재사용하여 작업을 처리하는 방식. 스레드를 재사용하면 스레드를 생성하고 소멸하는 오버헤드를 줄일 수 있어 성능이 향상됨.

## Thread Pool의 장점
- 성능 향상: 스레드의 재사용으로 스레드 생성과 소멸의 오버헤드 감소.
- 자원 관리: 최대 스레드 수 제한으로 시스템 자원의 효율적 관리.
- 응답 시간 단축: 작업을 큐에 넣고 즉시 반환으로 응답 시간 단축.
- 간단한 구현: 복잡한 멀티스레딩 코드 없이 병렬 작업 처리.

## Thread Pool의 주요 인터페이스와 클래스
- Executor: 작업 실행 인터페이스.
- ExecutorService: Executor의 하위 인터페이스로, 스레드 풀 관리 및 종료 기능 제공.
- Executors: 다양한 종류의 스레드 풀 생성 팩토리 클래스.
- ThreadPoolExecutor: 스레드 풀 직접 구현 클래스.

## Thread Pool의 종류
- Fixed Thread Pool:

고정된 개수의 스레드를 가지는 스레드 풀.
Executors.newFixedThreadPool(int nThreads) 메소드 사용.

예시:

```
ExecutorService fixedThreadPool = Executors.newFixedThreadPool(5);
```

Cached Thread Pool:

필요에 따른 스레드 생성 및 오래된 스레드 캐시 재사용.
Executors.newCachedThreadPool() 메소드 사용.
예시:

```
ExecutorService cachedThreadPool = Executors.newCachedThreadPool();
```

Single Thread Executor:

단일 스레드로 작업 처리 스레드 풀.
Executors.newSingleThreadExecutor() 메소드 사용.
예시:

```
ExecutorService singleThreadExecutor = Executors.newSingleThreadExecutor();
```

Scheduled Thread Pool:

일정한 시간 간격으로 작업 실행 스레드 풀.
Executors.newScheduledThreadPool(int corePoolSize) 메소드 사용.

예시:

```
ScheduledExecutorService scheduledThreadPool = Executors.newScheduledThreadPool(3);
```

Thread Pool 최적화
적절한 스레드 수 설정:

스레드 수는 시스템의 코어 수와 작업 특성에 따라 다름. CPU 바운드 작업은 코어 수와 같거나 약간 많은 스레드 사용, I/O 바운드 작업은 더 많은 스레드 사용. <br>

작업 큐 설정:

작업 큐의 크기를 적절히 설정하여 메모리 사용 관리. 큐가 가득 찬 경우 작업 거부 정책 설정. <br>

작업 거부 정책 설정:

AbortPolicy, CallerRunsPolicy, DiscardPolicy, DiscardOldestPolicy 등의 작업 거부 정책 설정. <br>

스레드 팩토리 사용:

ThreadFactory를 사용하여 스레드의 이름, 우선순위 등을 설정. 디버깅과 모니터링 용이. <br>

<br>

---

연관된 개념들

Future와 CompletableFuture
Fork/Join 프레임워크
Concurrency Utilities
ExecutorService 관리
모니터링 및 디버깅
블록킹 큐
동기화와 잠금
성능 최적화

1. Future와 CompletableFuture
Future와 CompletableFuture는 비동기 작업의 결과를 나타내는 객체로, 스레드 풀과 함께 사용됨.

Future:

비동기 작업 결과 객체.
작업 완료 여부 확인 및 결과 반환 가능.
ExecutorService의 submit 메서드로 비동기 작업 제출 시 Future 객체 반환.
<br>

CompletableFuture:

강력하고 유연한 비동기 작업 관리 기능 제공.
비동기 작업 체이닝 및 콜백 등록 가능
<br>

2. Fork/Join 프레임워크
Fork/Join 프레임워크는 병렬 작업을 작은 하위 작업으로 분할하고, 결과를 결합하는 데 사용됨. Java 7에서 도입되었으며, ForkJoinPool을 사용.

ForkJoinTask:
병렬 작업을 작은 하위 작업으로 분할, 결과 결합.
RecursiveTask<V>와 RecursiveAction 두 가지 유형.
RecursiveTask는 결과 반환 작업, RecursiveAction은 결과 미반환 작업.

<br>

3. Concurrency Utilities
자바는 다양한 동시성 유틸리티를 제공. 이 유틸리티들은 Thread Pool과 함께 사용되어 동시성 문제를 해결하는 데 도움을 줌.

CountDownLatch:

하나 이상의 스레드가 다른 스레드의 작업 완료까지 대기
<br>

CyclicBarrier:

여러 스레드가 공통 장벽 지점에서 만남을 대기.
<br>

Semaphore:

제한된 리소스를 여러 스레드가 접근 가능.
<br>

4. ExecutorService 관리
ExecutorService는 스레드 풀을 관리하고 제어하는 데 사용됨. 

주요 관리 작업:

종료:

shutdown() 메서드 호출로 스레드 풀의 새로운 작업 수신 중단.
shutdownNow() 메서드 호출로 현재 실행 중인 작업 중지 및 즉시 종료

작업 완료 대기:

awaitTermination(long timeout, TimeUnit unit) 메서드로 모든 작업 완료까지 대기.

5. 모니터링 및 디버깅
스레드 풀의 상태를 모니터링하고 디버깅.

ThreadPoolExecutor 메트릭:

ThreadPoolExecutor는 현재 실행 중인 스레드 수, 작업 큐 크기 등 다양한 메트릭 제공.

JMX (Java Management Extensions):

JMX를 사용하여 JVM의 다양한 메트릭 모니터링.
VisualVM, JConsole 등 도구 사용으로 실시간 모니터링 가능.

6. 블록킹 큐
Thread Pool은 작업 큐로 BlockingQueue를 사용.

ArrayBlockingQueue: 고정 크기의 배열 기반 큐.
LinkedBlockingQueue: 링크드 노드 기반 큐, 크기 제한이 없거나 제한할 수 있음.
PriorityBlockingQueue: 우선순위 기반 큐.
SynchronousQueue: 각 삽입을 대응하는 제거가 이루어질 때까지 대기하는 큐.

7. 동기화와 잠금
멀티스레드 환경에서는 동기화와 잠금이 중요함.

ReentrantLock:

명시적으로 락 제어 가능.

ReadWriteLock:

읽기와 쓰기 락 분리로 읽기 작업이 많은 경우 성능 개선

8. 성능 최적화
스레드 풀과 관련된 성능 최적화 요소:

적절한 스레드 수 설정:

CPU 바운드 작업: 스레드 수를 CPU 코어 수와 비슷하게 설정.
I/O 바운드 작업: 더 많은 스레드를 사용하여 대기 시간을 줄임.

작업 큐 크기 조정:

큐 크기를 적절히 조정하여 메모리 사용을 관리하고, 작업 거부 정책을 설정.

스레드 우선순위 설정:

스레드 팩토리를 사용하여 스레드 우선순위를 설정하고, 중요 작업에 높은 우선순위를 부여.