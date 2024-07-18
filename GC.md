# 가비지 컬렉션(GC)이란?

가비지 컬렉션은 JVM(Java Virtual Machine)이 자동으로 메모리를 관리하는 기능. 자바 프로그램에서 더 이상 사용되지 않는 객체를 식별하고 해제하여 메모리 누수를 방지하여 프로그래머가 수동으로 메모리를 관리하지 않아도 되게 하여 개발 생산성을 높이고 오류를 줄이는 데 큰 기여를 함.

## JVM 메모리 구조와 GC

- Heap: 모든 객체가 할당되는 공간. 가비지 컬렉션이 주로 수행되는 영역.
- Young Generation: 새로운 객체가 할당되는 공간. 여기에는 Eden, Survivor 0, Survivor 1 영역이 있음.
- Eden: 대부분의 새로운 객체가 처음 할당되는 곳.
- Survivor 0/1: GC 후 살아남은 객체가 이동되는 곳.
- Old Generation: Young Generation에서 살아남은 객체가 이동되는 공간. 장기적으로 생존하는 객체가 저장됨.
- Non-Heap: 메소드 영역, JIT 컴파일러의 코드 캐시 등이 포함됨.


## GC의 종류와 작동 방식
Serial GC:

특징: 단일 스레드로 작동하며, 모든 애플리케이션 스레드를 멈추고(GC pause) 가비지 컬렉션을 수행.
용도: 작은 애플리케이션 또는 단일 스레드 환경에 적합함.
설정 방법: -XX:+UseSerialGC

Parallel GC:

특징: 멀티 스레드를 사용하여 Young Generation과 Old Generation의 가비지 컬렉션을 병렬로 수행.
용도: 다중 프로세서 환경에서 성능을 높이는 데 적합함.
설정 방법: -XX:+UseParallelGC

CMS (Concurrent Mark-Sweep) GC:

특징: Old Generation의 가비지 컬렉션을 애플리케이션 스레드와 동시에 수행하여 짧은 GC pause를 제공.
용도: 응답 시간이 중요한 애플리케이션에 적합함.
설정 방법: -XX:+UseConcMarkSweepGC
비고: Java 9부터는 사용 중단(Deprecated)되었고, Java 14에서는 제거되었음.

G1 (Garbage First) GC:

특징: 힙 메모리를 여러 개의 작은 영역으로 나누어, 각 영역을 독립적으로 가비지 컬렉션. 예측 가능한 짧은 GC pause를 제공.
용도: 대용량 힙 메모리를 사용하는 애플리케이션에 적합함.
설정 방법: -XX:+UseG1GC

기본 GC: Java 9부터 기본 GC로 설정되었음.

ZGC (Z Garbage Collector):

특징: 매우 큰 힙 메모리에서 짧은 GC pause를 목표로 함. GC pause 시간이 10ms 이하로 유지되도록 설계되었음.
용도: 매우 큰 힙 메모리를 사용하는 애플리케이션에 적합함.
설정 방법: -XX:+UseZGC
도입: Java 11에서 도입되었음.

Shenandoah GC:

특징: 낮은 GC pause와 큰 힙 메모리를 목표로 함. ZGC와 유사하게 매우 짧은 pause 시간을 제공.
용도: 큰 힙 메모리와 낮은 응답 시간이 중요한 애플리케이션에 적합함.
설정 방법: -XX:+UseShenandoahGC
도입: Java 12에서 도입되었음.

## JDK 버전과 GC 선택
JDK 버전마다 지원하는 GC의 종류와 최적화가 다름. 최신 버전의 JDK를 사용하면 더 많은 GC 옵션과 성능 최적화를 활용할 수 있다.

JDK 8: Serial GC, Parallel GC, CMS GC, G1 GC <br>
JDK 9: Serial GC, Parallel GC, CMS GC, G1 GC (기본) <br>
JDK 11: Serial GC, Parallel GC, G1 GC (기본), ZGC <br>
JDK 12+: Serial GC, Parallel GC, G1 GC (기본), ZGC, Shenandoah GC <br>

## 경량 스레드(가상 스레드)와 GC
경량 스레드(가상 스레드)는 Project Loom의 일환으로 도입된 기능. 이는 많은 수의 스레드를 효율적으로 처리할 수 있도록 설계되었으며, GC와는 별개의 개념이지만 대규모 동시성 처리를 위한 부분.

가상 스레드는 기존의 운영 체제 스레드보다 가볍고, JVM 내부에서 효율적으로 관리된다.

Thread Pool과의 차이점: 가상 스레드는 스레드 풀과 달리 JVM이 관리하며, 많은 수의 스레드를 동시에 처리할 수 있어 대규모 트래픽 처리에 유리함.

## GC 튜닝
GC 튜닝은 애플리케이션의 성능을 최적화하는 중요한 작업입니다.

힙 메모리 크기 조정:

-Xms와 -Xmx 옵션을 사용하여 힙 메모리의 초기 크기와 최대 크기를 설정.

```
java -Xms512m -Xmx4g (MyApplication)
```

GC 옵션 설정:

애플리케이션의 특성에 맞는 GC를 선택하고, 관련 옵션을 설정.

```
java -XX:+UseG1GC -XX:MaxGCPauseMillis=200 (MyApplication)
```

GC 로그 확인:

GC 로그를 활성화하여 가비지 컬렉션이 어떻게 수행되는지 모니터링.

```
java -Xlog:gc (MyApplication)
```

## JVM 모니터링 도구 사용:

VisualVM, JConsole, Java Mission Control 등 도구를 사용하여 JVM의 메모리 사용량과 GC 동작을 실시간으로 모니터링.