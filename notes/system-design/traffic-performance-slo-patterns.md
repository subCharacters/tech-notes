# 대규모 트래픽 처리와 SLO: 캐시, 메시지 큐, 분산 아키텍처를 성능 목표로 관리하기

## 한 줄 요약

대규모 트래픽 처리는 서버 수를 늘리는 문제만이 아니라, 부하를 줄이고 비동기화하고 장애를 격리한 뒤 그 결과를 SLO로 관리하는 문제다.

## 왜 중요한가

트래픽이 커지면 느려지는 지점도 많아진다. DB가 먼저 버거워질 수 있고, 외부 호출이 병목이 될 수 있고, 순간적인 요청 폭증이 전체 시스템을 밀어낼 수 있다.

이때 필요한 것은 단순한 확장이 아니다. 어떤 부하를 줄일지, 어떤 작업을 뒤로 미룰지, 어디서 장애를 끊을지, 그리고 그 결과가 실제 목표를 만족하는지 판단하는 기준이 필요하다.

그래서 대규모 트래픽 처리는 패턴과 지표를 함께 봐야 한다.

## 대규모 트래픽 처리의 핵심 축

대규모 트래픽 처리의 핵심은 아래 네 축으로 정리할 수 있다.

| 축 | 설명 |
|---|---|
| Caching | DB나 외부 시스템 호출을 줄여 응답 속도를 높인다 |
| Message Queue | 동기 처리 부담을 줄이고 비동기 처리로 부하를 흡수한다 |
| Distributed Architecture | 시스템을 여러 부분으로 나누어 확장성과 장애 격리를 확보한다 |
| SLO | 서비스가 유지해야 할 성능 목표를 수치로 정의한다 |

이 네 가지는 서로 분리된 주제가 아니다. 패턴은 문제를 줄이는 수단이고, SLO는 그 수단이 실제로 효과가 있는지 판단하는 기준이다.

## SLO란 무엇인가

SLO는 Service Level Objective다. 서비스가 어느 정도의 성능 수준을 유지하겠다는 내부 목표값이다.

단순한 모니터링 값과는 다르다. SLO는 현재 서비스가 정상 수준인지, 목표를 위반했는지, 배포를 계속해도 되는지, 인프라를 확장해야 하는지, 알림을 발생시킬지, 장애 대응을 시작할지를 판단하는 기준이 된다.

대표적인 예시는 아래와 같다.

| SLO 종류 | 예시 |
|---|---|
| Latency SLO | p99 < 300ms |
| Availability SLO | 가용성 99.9% 이상 |
| Error Rate SLO | 에러율 1% 이하 |

## SLI, SLO, SLA 구분

비슷해 보이지만 역할은 다르다.

| 용어 | 의미 | 예시 |
|---|---|---|
| SLI | 실제 측정 지표 | API latency, error rate, availability |
| SLO | 내부 목표 | p99 < 300ms, error rate < 1% |
| SLA | 외부 계약 | 99.9% 미만 시 보상 |

SLI는 측정값이고, SLO는 목표값이며, SLA는 외부 약속이다. 운영에서는 이 셋을 섞지 않는 것이 중요하다.

## p95, p99의 의미

p95는 전체 요청 중 95%가 해당 시간 안에 끝났다는 의미다. p99는 전체 요청 중 99%가 해당 시간 안에 끝났다는 의미다.

이 값들은 평균이 아니다. 분포 기반 지표다. 평균은 일부 느린 요청을 숨길 수 있기 때문에, tail latency를 보려면 p95와 p99를 함께 보는 편이 현실적이다.

특히 사용자 체감 문제는 평균보다 느린 꼬리 구간에서 더 자주 드러난다.

## 도메인별 성능 기준

아래 기준은 공식 표준이 아니다. 실무에서 경험적으로 많이 참고하는 값에 가깝다. 서비스 성격과 비즈니스 영향에 따라 달라질 수 있다.

| 도메인 | 통용 기준 | 이유 |
|---|---:|---|
| HFT, 고빈도 거래 | p99 < 500μs | 마이크로초 단위 경쟁 |
| 결제 / 체크아웃 | p99 < 200ms | 1% 느림도 매출에 직접 영향 |
| 일반 REST API | p95 < 500ms | 가장 널리 쓰이는 웹 API 기준 |
| 내부 마이크로서비스 | p95 < 100ms | 서비스 간 호출이므로 더 엄격 |
| 분석 파이프라인 | p95 < 5s | 응답을 기다리는 사용자가 적음 |

중요한 것은 숫자를 그대로 가져오는 것이 아니라, 도메인별로 어떤 지연이 비즈니스에 영향을 주는지 먼저 정의하는 일이다.

## 대규모 트래픽 처리 패턴

### Caching

Caching은 자주 조회되는 데이터를 빠른 저장소에 두고, DB나 외부 시스템 호출을 줄이는 방식이다.

핵심 용어는 아래 정도로 정리할 수 있다.

- `Cache Hit`: 캐시에서 바로 값을 찾은 경우
- `Cache Miss`: 캐시에 값이 없어 원본 저장소까지 내려가는 경우
- `Cache Hit Rate`: 전체 조회 중 캐시 적중 비율
- `TTL`: 캐시 유효 시간
- `Eviction`: 메모리 압박이나 정책에 따라 캐시를 제거하는 과정

캐시의 목적은 단순히 빠르게 보이게 하는 것이 아니다. 비싼 호출을 줄여서 응답 시간과 원본 시스템 부하를 함께 낮추는 데 있다.

주의할 문제는 `Cache Stampede`다. 많은 키가 동시에 만료되거나 인기 키가 비는 순간, 요청이 한꺼번에 원본 시스템으로 몰릴 수 있다.

짧게 정리하면 방어 방법은 아래와 같다.

- TTL 랜덤 지터
- Single Flight / Lock
- Stale-While-Revalidate
- 캐시 사전 갱신
- 요청 제한

### Message Queue

Message Queue는 작업을 즉시 끝내지 않고 큐에 넣은 뒤, Consumer가 나중에 처리하게 하는 구조다.

이 패턴의 핵심은 비동기 처리다. 사용자 요청 경로에서 무거운 작업을 떼어내면 응답 시간을 줄일 수 있고, 순간적인 트래픽도 큐가 완충할 수 있다.

같이 봐야 할 용어는 아래와 같다.

- `Backpressure`: 생산 속도가 소비 속도를 넘을 때 입력을 제한하거나 완화하는 제어 방식
- `Consumer Lag`: 생산된 메시지를 소비자가 따라가지 못해 생기는 지연
- `Queue Depth`: 큐에 쌓여 있는 메시지 양
- `Idempotency`: 같은 메시지가 여러 번 처리돼도 결과가 안전하도록 만드는 성질
- `DLQ`: 반복 실패 메시지를 본 흐름에서 분리해 보관하는 대기열

큐 기반 시스템에서는 “한 번만 전달”을 믿기보다, “여러 번 전달되어도 안전한 처리”를 설계해야 한다.

멱등성과 DLQ는 구현 세부보다 운영 안정성과 더 가깝다. 멱등성이 없으면 재시도 자체가 위험해지고, DLQ가 없으면 실패 메시지가 전체 처리 흐름을 오래 막을 수 있다.

### Distributed Architecture

분산 아키텍처는 시스템을 여러 서버, 서비스, 데이터 저장소로 나누는 구조다. 확장성과 장애 격리를 얻기 쉬워지지만, 호출 경로와 운영 복잡도는 올라간다.

자주 보는 개념은 아래와 같다.

- `샤딩`: 데이터를 여러 저장소로 수평 분산해 저장하는 방식
- `파티셔닝`: 큰 데이터 집합을 기준에 따라 나누어 관리하는 방식
- `Circuit Breaker`: 반복 실패 구간으로의 호출을 일시 차단해 장애 전파를 막는 장치
- `Fallback`: 주 경로가 실패했을 때 사용할 대체 응답이나 대체 처리
- `Degraded Mode`: 일부 비핵심 기능을 줄이고 핵심 기능만 유지하는 운영 모드

이 구조의 목적은 무조건 쪼개는 것이 아니다. 확장성, 독립 배포, 장애 격리가 실제로 필요한 곳에서 비용을 감수하고 분리하는 것이다.

## API / 웹 시스템에서의 성능 지표

API나 웹 시스템에서는 보통 요청 단위로 지표를 본다. 사용자나 상위 시스템이 직접 응답을 기다리기 때문이다.

주요 지표는 아래와 같다.

- request count
- latency p50/p95/p99
- error rate
- throughput
- availability
- timeout count
- dependency latency
- DB query latency
- cache hit rate
- thread pool usage
- connection pool usage

예시 SLO는 아래처럼 잡을 수 있다.

| 항목 | 예시 |
|---|---|
| Latency SLO | p95 < 500ms |
| Strict Latency SLO | p99 < 1s |
| Availability SLO | 99.9% 이상 |
| Error Rate SLO | 1% 이하 |
| Timeout SLO | timeout rate < 0.1% |

요청 기반 시스템에서는 p95/p99와 에러율, 가용성을 함께 봐야 한다. 레이턴시만 좋고 타임아웃이 늘면 목표를 달성했다고 보기 어렵다.

## Batch 시스템에서의 성능 지표

Batch 시스템은 API와 다르다. 요청 하나의 응답 시간을 재는 방식으로는 운영 현실을 설명하기 어렵다.

이유는 단순하다.

- Job 실행 횟수가 적을 수 있다
- 하루 1회 실행이면 샘플 수가 부족하다
- 전체 Job 시간은 데이터 양에 따라 크게 변한다
- Step별 병목이 다를 수 있다
- Chunk 단위로 보면 샘플 수가 늘어난다

Batch에서 주로 보는 지표는 아래와 같다.

| 측정 대상 | 설명 |
|---|---|
| Job Duration | 전체 Job 실행 시간 |
| Step Duration | Step별 실행 시간 |
| Chunk Duration | Chunk 하나 처리 시간 |
| Item Processing Time | Item 하나 처리 시간 |
| Throughput | 초당/분당 처리 건수 |
| Read Count | 읽은 건수 |
| Write Count | 쓴 건수 |
| Skip Count | 스킵된 건수 |
| Retry Count | 재시도 건수 |
| Error Count | 실패 건수 |
| Commit Count | 커밋 횟수 |
| Rollback Count | 롤백 횟수 |
| Data Freshness | 데이터 반영 지연 |
| Lag | 원천 데이터와 처리 완료 데이터 사이 지연 |

Batch에서는 완료 시간뿐 아니라 데이터 신선도와 처리 지연도 중요하다. 작업이 끝나도 결과가 너무 늦게 반영되면 운영 목표를 만족하지 못할 수 있다.

## Spring Batch에서 Chunk Duration이 현실적인 이유

Spring Batch는 보통 chunk-oriented processing 구조를 사용한다.

```text
ItemReader → ItemProcessor → ItemWriter → Commit
```

예를 들어 아래처럼 동작할 수 있다.

```text
chunk size = 100
전체 item = 100,000
chunk 수 = 1,000
```

Job은 하루 한 번 실행되더라도 chunk 샘플은 1,000개가 생긴다. 그래서 Job 단위보다 훨씬 많은 관측 데이터를 확보할 수 있다.

이렇게 되면 아래 같은 지표가 현실적으로 가능해진다.

- chunk duration p50
- chunk duration p95
- chunk duration p99
- chunk throughput
- slow chunk count
- max chunk duration

Chunk Duration은 API의 응답 시간과 같은 뜻은 아니지만, 처리 흐름이 일정하게 반복되는 Batch에서는 병목 감지에 유용하다.

다만 Chunk Duration만으로 원인을 바로 알 수는 없다. 한 chunk 안에는 read, process, write, commit, retry, skip 시간이 섞여 있기 때문에 필요하면 더 세분화해야 한다.

## 패턴과 지표 연결

패턴은 도입 자체보다, 도입 뒤에 어떤 지표가 바뀌는지로 평가해야 한다.

| 패턴 | 해결하는 문제 | 봐야 할 지표 |
|---|---|---|
| Caching | DB 부하, 응답 지연 | cache hit rate, miss rate, latency p95/p99 |
| Cache Stampede 방어 | 캐시 만료 시 DB 폭주 | DB QPS, cache miss spike, latency spike |
| TTL / Eviction | 캐시 최신성/메모리 관리 | eviction count, stale response count |
| Message Queue | 동기 처리 부담, 순간 트래픽 | queue depth, consumer lag, publish rate |
| Backpressure | 처리량 초과 | reject count, queue depth, lag 증가율 |
| Consumer Lag | 비동기 처리 지연 | lag, oldest message age |
| Idempotency | 중복 처리 문제 | duplicate count, processed event count |
| DLQ | 실패 메시지 격리 | DLQ count, retry count |
| Sharding | DB 수평 확장 | shard별 QPS, shard별 latency |
| Partitioning | 대용량 테이블 관리 | partition별 query time |
| Circuit Breaker | 장애 전파 차단 | open count, failure rate, timeout count |
| Fallback | 대체 응답 | fallback count, fallback success rate |
| Degraded Mode | 핵심 기능 보호 | degraded mode duration, core API success rate |

지표 없이 패턴만 도입하면 운영 판단이 흐려진다. 반대로 패턴과 지표를 같이 설계하면, 실제로 부하가 줄었는지와 목표를 만족하는지 훨씬 분명하게 볼 수 있다.

## 주의할 점

아래 다섯 가지는 특히 자주 오해되는 부분이다.

1. p95/p99는 평균이 아니다.
2. p99는 샘플 수가 적으면 의미가 약하다.
3. 도메인별 기준은 절대 표준이 아니다.
4. 성능 지표는 단독으로 보면 위험하다.
5. Batch는 완료 시간과 데이터 신선도가 중요하다.

예를 들어 p99만 보고 좋아 보여도 에러율이 증가하고 있을 수 있다. 반대로 Job Duration만 줄었는데 데이터 반영 지연이 커졌다면 운영 품질은 나빠졌을 수 있다.

## 핵심 정리

1. 대규모 트래픽 처리는 서버를 늘리는 문제만이 아니다.
2. 캐시는 DB나 외부 시스템 호출을 줄이는 패턴이다.
3. 메시지 큐는 동기 처리 부담을 줄이고 부하를 흡수하는 패턴이다.
4. 분산 아키텍처는 확장성과 장애 격리를 얻는 대신 복잡도를 증가시킨다.
5. SLO는 서비스가 유지해야 할 내부 성능 목표다.
6. p95/p99는 평균이 아니라 분포 기반 지표다.
7. API에서는 요청 단위 latency p95/p99가 유용하다.
8. Batch에서는 Job/Step/Chunk/Item 단위로 지표를 나눠야 한다.
9. Spring Batch에서는 chunk duration p95/p99가 현실적인 관찰 지표가 될 수 있다.
10. 패턴을 적용한 뒤에는 반드시 지표로 효과를 확인해야 한다.

## 결론

대규모 트래픽 처리에서는 캐시, 메시지 큐, 분산 아키텍처 같은 패턴이 자주 등장한다. 하지만 중요한 것은 패턴 이름 자체가 아니다. 각 패턴이 어떤 비용을 줄이고 어떤 실패를 완화하는지, 그리고 그 결과가 실제 목표를 만족하는지를 함께 봐야 한다.

SLO는 그 판단 기준이 된다. API에서는 요청 단위 지표가 중심이 되고, Batch에서는 Job보다 더 세밀한 Step, Chunk, Item 단위 관찰이 중요해질 수 있다. 특히 Spring Batch에서는 chunk duration이 운영 현실과 샘플 수 사이의 균형을 잡는 지표가 되기 쉽다.

결국 패턴은 수단이고, 지표는 검증 도구다. 둘을 같이 설계해야 운영 가능한 시스템이 된다.
