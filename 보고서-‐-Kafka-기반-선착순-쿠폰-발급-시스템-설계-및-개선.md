# 1. 📌 목적

## 1-1 기존의 방식 - Redis

### 1-1-1 선착순 쿠폰 발급 요청

- 자료구조: 쿠폰 발급 대기 큐를 관리하기 위해 Redis의 Sorted Set 자료구조를 사용합니다.

- Key: coupon:{couponId}:issued

- Value: 유저 ID (쿠폰을 발급받으려는 유저의 ID)

- Score: 발급 요청 시점의 타임스탬프로, Redis Sorted Set에서 점수(score)로 사용됩니다. 이렇게 함으로써, 가장 먼저 요청한 유저부터 발급할 수 있습니다.

![image](https://github.com/user-attachments/assets/9615652f-2a57-4681-9bc0-27d303420645)
1. 발급 요청: 사용자가 쿠폰을 발급받기 위해 시스템에 요청을 보냅니다.

2. Redis에 요청 추가: 유저의 쿠폰 요청은 Redis의 Sorted Set에 타임스탬프를 점수로 사용하여 선착순으로 저장됩니다. 이때 유저 ID가 값(value)으로 저장되어 발급 순서를 관리합니다.

### 1-1-2 유저 선착순 쿠폰 발급

![image](https://github.com/user-attachments/assets/686a2718-b047-4181-8ce2-09f93eabdd38)
1. 스케줄러는 주기적으로 쿠폰 발급 요청합니다.
2. Redis는 유저를 선착순으로 관리하고, 발급 대기 큐에서 유저를 처리합니다.
3.  DB는 발급된 쿠폰 상태와 유저 쿠폰 정보를 저장하여, 영속성을 보장하고 중복 발급을 방지합니다.

## 1-2 왜 Kafka 기반 선착순 쿠폰 발급 시스템을 적용해야 하는가?

### 1-2-1 시스템 성능 향상
- 기존 시스템의 문제점: 선착순 쿠폰 발급 시스템에서 유저 대기 상태와 발급 상태를 데이터베이스에서 처리하는 경우, 발급 대기 큐와 상태 정보를 매번 데이터베이스에서 조회해야 하므로 성능 저하와 높은 데이터베이스 부하가 발생할 수 있습니다. 특히 동시성 문제가 발생할 수 있고, 트래픽이 많은 서비스에서 응답 지연과 데이터베이스의 병목 현상이 심각해질 수 있습니다.

- Kafka 기반 시스템 적용: Kafka는 고성능 분산 메시징 시스템으로, 메시지를 빠르고 안정적으로 처리할 수 있습니다. Kafka를 사용하여 발급 대기 큐를 비동기 처리로 관리하면, 데이터베이스에 대한 의존성을 줄이고 발급 대기 유저 리스트를 메시지 큐를 통해 효율적으로 관리할 수 있습니다. 이를 통해 발급 속도를 크게 향상시키고, 트래픽 폭증 시에도 높은 성능을 유지할 수 있습니다.

### 1-2-2 시스템 확장성
- Kafka의 분산 처리 기능: Kafka는 수평 확장성을 제공하며, 분산 시스템을 통해 많은 양의 데이터를 처리할 수 있습니다. Kafka의 파티션과 복제 기능을 활용하면, 선착순 쿠폰 발급 시스템에서 발급 대기 유저 데이터를 효과적으로 분산시켜 처리할 수 있습니다. Kafka는 높은 처리량과 내구성을 보장하며, 서비스가 커질수록 자연스럽게 확장할 수 있는 환경을 제공합니다.

### 1-2-3 실시간 처리 및 동시성 문제 해결
- 실시간 처리: Kafka는 실시간 데이터 스트리밍을 지원하므로, 쿠폰 발급 대기 상태를 비동기적이고 실시간으로 처리할 수 있습니다. 이를 통해 대기 중인 유저에 대한 발급 처리 속도를 즉시 처리할 수 있으며, 대기 시간에 대한 불만을 최소화할 수 있습니다.
- 동시성 처리: 선착순 발급 시스템에서 중요한 점은 동시성 문제입니다. Kafka는 분산 처리를 지원하므로 유저들이 동시에 쿠폰을 발급받으려고 할 때도 경쟁 상태를 해결할 수 있습니다. Kafka의 파티션과 메시지 순서 보장 기능을 활용하여, 선착순으로 유저들에게 쿠폰을 정확히 발급할 수 있습니다.

# 2. ✅ 해결 방안

### 2-1 선착순 쿠폰 발급 요청

- topics: coupon.v1.issue

- key: 쿠폰 ID (쿠폰을 발급받으려는 쿠폰의 ID)

![image](https://github.com/user-attachments/assets/43b6fffb-d500-4de1-ada1-f17eabe2f841)
1. 발급 요청: 사용자가 쿠폰을 발급받기 위해 시스템에 요청을 보냅니다.

2. 카프카에 요청 추가: Producer는 coupon.v1.issue라는 카프카의 토픽에 메시지를 발행합니다. 이때 메시지의 key는 쿠폰 ID이고, value는 발급 요청에 필요한 데이터(예: 사용자 ID, 쿠폰 정보)입니다.

3. 카프카 브로커에 메시지 저장: Kafka Producer는 KafkaTemplate을 사용하여 카프카 브로커에 메시지를 전송합니다.

```java
@RequiredArgsConstructor
@Service
public class CouponService {

    @Transactional
    public CouponInfo.CouponActivation addCouponToQueue(CouponCommand.IssuedCoupon command) {

        // 1. 주어진 CouponId로 쿠폰을 조회하고, 없으면 예외를 발생시킴
        Coupon couponById = couponRepository.findCouponById(command.getCouponId())
                .orElseThrow(() -> new BusinessException(BusinessError.COUPON_NOT_FOUND));

        // 2. 쿠폰의 잉여 수량을 확인하여 0 이하일 경우 발급 불가 처리
        if (couponById.getQuantity() <= 0) {
            throw new BusinessException(BusinessError.COUPON_ISSUE_LIMIT_EXCEEDED);  // 발급 한도를 초과한 경우 예외 발생
        }

        // 3. 쿠폰 발급 이벤트 생성. 쿠폰 ID와 사용자 ID를 포함한 이벤트를 생성
        CouponEvent.issued event = CouponEvent.issued.from(couponById.getId(), command.getUserId());

        // 4. 쿠폰 발급 이벤트를 발행하여, 외부 시스템 혹은 다른 서비스에서 이 이벤트를 수신하도록 함
        couponEventPublisher.publish(event);

        // 5. 쿠폰 발급을 완료하고, 발급된 쿠폰의 정보를 반환
        return CouponInfo.CouponActivation.from(command.getUserId(), command.getCouponId());
    }
}
```

```java
@Component
@RequiredArgsConstructor
public class CouponEventExternalPublisher implements CouponEventPublisher {

    private final KafkaTemplate<String, Object> kafkaTemplate;

    @Override
    public void publish(CouponEvent.issued event) {
        kafkaTemplate.send("coupon.v1.issue", String.valueOf(event.getCouponId()), event);
    }
}
```


### 2-2 유저 선착순 쿠폰 발급

- topics: coupon.v1.issue

- key: 쿠폰 ID (쿠폰을 발급받으려는 쿠폰의 ID)

![image](https://github.com/user-attachments/assets/607867cd-e7c8-4829-928a-00ffe1006ec4)

1. 컨슈머가 카프카 브로커에게 메시지 요청: 컨슈머는 coupon.v1.issue 토픽을 구독하고 있으며, 카프카 브로커에 저장된 메시지를 가져옵니다.

2. 유저 선착순 쿠폰 발급 요청: 컨슈머가 발급 요청 메시지를 받으면, 메시지에서 쿠폰 ID와 사용자 정보를 추출하여 쿠폰 발급을 시작합니다.

```java

@Configuration
public class KafkaTopicConfig {

    @Bean
    public NewTopic couponIssueTopic() {
        return TopicBuilder.name("coupon.v1.issue")
                .partitions(1)
                .replicas(1)
                .build();
    }
}
```

- 해당 토픽은 1개의 파티션을 갖습니다.

```java
@Component
@RequiredArgsConstructor
public class CouponEventListener {

    private final CouponService couponService;

    @KafkaListener(topics = "coupon.v1.issue", batch = "true")
    public void consume(List<CouponEvent.issued> event, Acknowledgment ack,
                        @Header(KafkaHeaders.RECEIVED_KEY) List<String> key
    ) {

        String couponId = key.get(0);
        CouponCommand.IssuedCouponBatch command = from(Long.valueOf(couponId), event);

        couponService.issueCoupon(command);

        ack.acknowledge();

    }

}
```

- batch = "true"는 배치 처리(batch processing)를 활성화하는 설정입니다. 
- 이 설정은 Kafka 컨슈머가 메시지를 한 번에 여러 개 받아서 처리하도록 합니다. 기본적으로 Kafka 컨슈머는 하나의 메시지를 처리할 때마다 consume 메서드가 호출되는데, batch = "true"로 설정하면 여러 메시지를 한 번에 처리할 수 있게 됩니다.

```java
@RequiredArgsConstructor
@Service
public class CouponService {

    @Transactional
    public void issueCoupon(CouponCommand.IssuedCouponBatch command) {

        // 1. 주어진 CouponId로 쿠폰을 조회하고, 없으면 예외를 발생시킴
        Coupon coupon = couponRepository.findCouponById(command.getCouponId())
                .orElseThrow(() -> new BusinessException(BusinessError.COUPON_NOT_FOUND));

        // 2. 쿠폰의 잉여 수량을 확인하여 0 이하일 경우 발급 불가 처리
        if (coupon.getQuantity() <= 0) {
            throw new BusinessException(BusinessError.COUPON_ISSUE_LIMIT_EXCEEDED);
        }

        // 3. 발급할 쿠폰 수를 제한 (쿠폰 수량만큼 유저에게 발급)
        List<CouponCommand.IssuedCoupon> limit = command.getIssuedCouponDetail()
                .stream()
                .limit(coupon.getQuantity())
                .toList();

        // 4. 이미 발급된 유저의 쿠폰 ID를 조회하여 중복 발급을 방지
        Set<Long> existCouponUserIds = couponRepository.findUserCouponsByCouponId(command.couponId)
                .stream()  // 이미 발급된 사용자들의 쿠폰 ID를 가져오기
                .map(UserCoupon::getUserId)
                .collect(Collectors.toSet());

        // 5. 중복되지 않는 유저에게만 새로운 UserCoupon 객체 생성하여 발급 대기 리스트에 추가
        List<UserCoupon> userCoupons = limit
                .stream()
                .filter(v -> !existCouponUserIds.contains(v.getUserId()))  // 이미 발급된 유저는 제외
                .map(v -> UserCoupon.builder()
                        .couponId(v.getCouponId())
                        .userId(v.getUserId())
                        .used(false)
                        .build())
                .toList();

        // 6. 발급된 쿠폰 수만큼 수량 감소
        coupon.decrease(userCoupons.size());

        // 7. 쿠폰 수량을 감소시키고 데이터베이스에 반영
        couponRepository.save(coupon);

        // 8. 새로 생성된 UserCoupon 객체들을 저장하여 발급 처리
        couponRepository.saveAll(userCoupons);
    }
}
```

- 기존 방식: 쿠폰 상태를 추가하여 발급 가능 상태인 쿠폰에 대해서만 발급이 이루어지도록 보호 기능을 강화하였습니다.<br>쿠폰 상태를 AVAILABLE로 설정하고, ISSUED나 EXPIRED 상태인 쿠폰은 발급할 수 없도록 하여, 발급 가능한 쿠폰만을 처리하도록 했습니다.<br>이를 통해, 발급 상태에 따른 불필요한 발급을 방지하고, 쿠폰 재고와 발급 상태를 보다 명확하고 안전하게 관리할 수 있게 되었습니다.

- 변경된 방식: 변경된 방식에서는 발급 대기 큐를 카프카 토픽을 통해 비동기적으로 관리하며, 쿠폰 발급 요청을 카프카 메시징 시스템을 통해 처리합니다.

# 3. 📊 테스트 및 결과 분석

### 3-1 선착순 쿠폰 발급 요청
```java
    @Nested
    @DisplayName("유저 선착순 쿠폰 발급 이벤트 발행 테스트")
    class AddCouponToQueueTest {

        @Test
        @DisplayName("성공")
        void success1() {

            // given
            User user = RandomGenerator.getFixtureMonkey()
                    .giveMeBuilder(User.class)
                    .set("id", null)
                    .build()
                    .sample();
            entityManager.persist(user);

            Coupon coupon = RandomGenerator.getFixtureMonkey()
                    .giveMeBuilder(Coupon.class)
                    .set("id", null)
                    .set("quantity", 1L)
                    .set("endedDate", LocalDateTime.now().plusDays(1))  // 만료된 쿠폰
                    .set("status", Coupon.Status.AVAILABLE)
                    .build()
                    .sample();
            entityManager.persist(coupon);

            CouponCommand.IssuedCoupon issuedCoupon = CouponCommand.IssuedCoupon.builder()
                    .userId(user.getId())
                    .couponId(coupon.getId())
                    .build();

            // when
            sut.addCouponToQueue(issuedCoupon);


            // then
            verify(couponEventPublisher, times(1))
                    .publish(any(CouponEvent.issued.class));

        }

        @Test
        @DisplayName("실패 - 잘못된 쿠폰 ID로 이벤트 발행하지 않음")
        void addCouponToQueue() {

            // given
            long invalidCouponId = RandomGenerator.nextPositiveLong(Long.MAX_VALUE);

            CouponCommand.IssuedCoupon issuedCoupon = CouponCommand.IssuedCoupon.builder()
                    .userId(1L)
                    .couponId(invalidCouponId)
                    .build();

            // when

            // then
            assertThatThrownBy(() -> sut.addCouponToQueue(issuedCoupon))
                    .isInstanceOf(BusinessException.class)
                    .hasMessage(BusinessError.COUPON_NOT_FOUND.getMessage());

            verify(couponEventPublisher, times(0))
                    .publish(any(CouponEvent.issued.class));

        }
    }
```
- 통합테스트가 더 효과적인 테스트라고 판단 하여 통합테스트로 진행 하였습니다.
- 성공적인 시나리오: 유저와 쿠폰 데이터를 미리 준비한 후, addCouponToQueue 메서드를 호출하여 쿠폰 발급 이벤트가 제대로 발행되는지 확인했습니다.
- 실패한 시나리오: 잘못된 쿠폰 ID로 발급 요청을 보내면, 비즈니스 예외가 발생하고 이벤트는 발행되지 않음을 검증합니다.

# 4. ⚠️ 한계점 및 고민

### 4-1 유저 선착순 쿠폰 발급

#### 4-1-1 토픽 설정 문제

- 문제: 현재 Kafka 토픽이 1개의 파티션과 1개의 복제본으로 설정되어 있습니다. 이는 작은 시스템에서는 문제가 없을 수 있지만, 트래픽이 많아지면 성능이 제한될 수 있습니다. 파티션 수가 적으면 Kafka 클러스터가 처리할 수 있는 데이터의 양이 제한되며, 확장성에 제약이 생깁니다. 또한, 1개의 복제본만 설정하면 브로커 장애 발생 시 데이터 손실이 발생할 수 있습니다.

- 해결 방안: 파티션 수와 복제본 수를 늘려 시스템의 확장성을 높이고 데이터의 내구성을 보장하는 것이 필요합니다. 

# 5. 🏁 결론

이번 선착순 쿠폰 발급 시스템은 Kafka를 이용한 분산 메시징 시스템으로 기존 Redis 기반 시스템을 개선하고 성능과 확장성을 강화하는 방향으로 전환되었습니다. 이를 통해 다음과 같은 장점이 있었습니다.

- 확장성 제공: Kafka는 높은 처리량과 수평 확장성을 제공하므로, 서비스 규모가 커져도 원활한 처리 능력을 유지할 수 있습니다. 또한, 쿠폰 발급을 위한 별도의 큐 시스템을 관리할 수 있어 시스템 확장이 용이해졌습니다.

- 실시간 처리: Kafka를 사용함으로써 실시간으로 발급 대기 유저를 처리할 수 있어, 사용자 경험을 개선하고 대기 시간 문제를 해결할 수 있었습니다.
