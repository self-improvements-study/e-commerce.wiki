# 1. 📌 목적

- 기존의 Spring 이벤트 기반 시스템을 Kafka 메시징 시스템으로 전환하는 것입니다.<br>기존의 Spring 이벤트 기반 시스템은 내부적인 이벤트 처리 방식으로 비동기적 메시징을 구현하고 있었으나,<br>Kafka를 사용하여 분산 시스템에 적합한 고성능 메시징 시스템으로의 전환 합니다.<br>이를 통해 성능 향상과 확장성을 확보하고, 실시간 주문 정보 처리의 효율성을 높이려고 합니다.

# 2. 🧠 분석

### 2-1 메시징 시스템 비교

특징 | Kafka | RabbitMQ | Redis
-- | -- | -- | --
처리 방식 | 분산형 메시징 시스템, 고속 스트리밍 지원 | 큐 기반 메시징 시스템, 낮은 대기 시간 | 캐시 시스템이지만 Pub/Sub 방식 사용
성능 | 초고속 처리, 높은 처리량, 병렬 처리 | 낮은 처리량, 높은 대기 시간 가능 | 빠른 캐시 처리, 고속 Pub/Sub
확장성 | 수평 확장성 뛰어남, 분산 처리 | 수평 확장성 좋으나, Kafka보다 제한적 | 수평 확장성 좋음, 분산 캐시 처리 가능
순서 보장 | 파티션 내 순서 보장, 파티션 간 순서 보장 안 됨 | 메시지 순서 보장, 기본적으로 순서 유지 | 메시지 순서 보장(Pub/Sub 방식에서)
메시지 보존 | 무제한 보존 가능, Retention 설정 가능 | 메시지 즉시 삭제, 보존 기간 설정 가능 | 메시지 TTL 설정 가능, 내부 저장 가능
내구성 | 높은 내구성, 메시지 복제, 영구 저장 | 메시지 확인 및 ACK | 영구 저장 가능, 내구성은 옵션에 따라 다름
성공적인 시스템 사용 사례 | 대규모 데이터 처리, 로그 처리 시스템, 실시간 데이터 스트리밍 | 모바일 알림, 작은 트래픽에 적합 | 빠른 캐시 처리, 실시간 알림 시스템, 게임 서버

### 2-2 왜 Kafka를 적용해야 하는가?

#### 2-2-1 성능 향상
- Kafka는 초고속 처리를 지원하며, 높은 처리량과 병렬 처리 능력을 갖추고 있습니다. 이로 인해 대규모 주문 데이터를 처리하는 데 있어 성능 저하 없이 실시간으로 데이터를 처리할 수 있습니다.

#### 2-2-2 확장성 확보
- Kafka는 수평 확장성이 뛰어나며, 여러 개의 파티션을 통해 데이터를 분산 처리할 수 있습니다. 이는 주문 트래픽이 급증해도 성능 저하 없이 처리할 수 있게 도와줍니다. Kafka 클러스터는 브로커를 추가하여 손쉽게 수평 확장이 가능합니다.
- RabbitMQ와 Redis도 확장성이 있지만, Kafka는 대규모 데이터 스트리밍에 최적화되어 있어 트래픽 급증 시 확장성에서 더욱 뛰어난 성능을 발휘합니다.

#### 2-2-3 메시지 순서 보장
- Kafka는 파티션 내 순서 보장을 제공하며, 동일한 key를 가진 메시지가 같은 파티션에 배정되므로, 순서 보장을 할 수 있습니다. 이는 주문 데이터 처리에 있어 순서대로 처리해야 하는 경우에 매우 중요한 기능입니다. 반면 Redis와 RabbitMQ는 순서 보장에 한계가 있을 수 있습니다.

#### 2-2-4 내구성 및 장애 복구
- Kafka는 메시지 복제와 내구성을 기본으로 제공합니다. 메시지가 여러 브로커에 복제되어 저장되므로, 장애가 발생해도 메시지를 안전하게 보존하고 복구할 수 있습니다.
- Redis와 RabbitMQ는 메시지 내구성을 제공하지만, 기본적으로 Kafka만큼 강력한 복제와 장기 보존 기능을 제공하지 않으며, 메시지 유실이 발생할 수 있습니다.

#### 2-2-5 결론
- Kafka는 고성능, 확장성, 메시지 내구성, 순서 보장, 실시간 데이터 처리가 필요한 대규모 시스템에서 최적의 선택입니다. 

### 2-3 Kafka 시스템 개요 및 주요 구성 요소

![image](https://github.com/user-attachments/assets/e5824d98-3624-4bd0-9e3c-680e9c1740e2)

#### 2-3-1 프로듀서
- 프로듀서는 메시지를 Kafka 토픽에 전송하는 클라이언트입니다.
- 메시지는 key에 따라 파티션에 할당되고, 해당 파티션에서 순서대로 처리됩니다.

#### 2-3-2 카프카 클러스터
- 카프카 클러스터는 여러 개의 브로커로 구성됩니다.
- 클러스터는 데이터를 안전하게 저장하고, Consumer와 Producer의 메시지 전송을 관리합니다.

#### 2-3-3 컨슈머
- 컨슈머는 Kafka에서 메시지를 소비하는 역할을 합니다.
- Consumer는 Kafka 토픽에서 메시지를 읽고 처리하며, Consumer Group에 속할 수 있어 여러 Consumer들이 병렬로 메시지를 처리할 수 있습니다.
- 메시지는 오프셋을 통해 어디까지 읽었는지 추적됩니다.

#### 2-3-4 주키퍼 클러스터
- 주키퍼는 Kafka 클러스터의 메타데이터 관리 및 클러스터 상태를 추적하는 역할을 합니다.
- 주키퍼는 브로커와 파티션 관리, 리더 선출 등을 담당하여 Kafka 클러스터의 안정성을 보장합니다.
- KRaft mode를 사용하여 주키퍼 없이 운영이 가능해졌습니다.


![image](https://github.com/user-attachments/assets/8e96f3f6-46b3-4038-8c04-1be74bbf2bba)

#### 2-3-5 브로커
- 브로커는 Kafka 클러스터의 메시지를 저장하고 Consumer에게 메시지를 제공하는 서버입니다.
- 각 브로커는 토픽을 관리하며, 여러 브로커들이 협력하여 클러스터를 이루고 데이터를 복제하여 내구성을 보장합니다.

#### 2-3-5 토픽
- 토픽은 메시지를 카테고리별로 구분하여 저장하는 Kafka의 기본 단위입니다.
- Producer는 메시지를 특정 토픽에 전송하고, Consumer는 해당 토픽에서 메시지를 읽습니다.
- 파티션을 이용해 토픽을 분산 처리하고, 병렬 처리가 가능합니다.

#### 2-3-6 오프셋
- 오프셋은 파티션 내 메시지의 위치를 추적하는 번호입니다.
- Consumer는 메시지를 읽을 때 오프셋을 기준으로 어디까지 읽었는지 관리합니다.
- 오프셋을 관리함으로써 메시지 중복 소비를 방지하고, 메시지 처리 상태를 추적할 수 있습니다.

#### 2-3-7 리밸런스
- 리밸런스는 Consumer Group이 변경될 때, 파티션을 Consumer들 간에 재분배하는 과정입니다.
- Consumer가 추가되거나 제거될 때 파티션 할당을 새롭게 재조정하여 모든 Consumer가 데이터를 균등하게 처리하도록 보장합니다.
- 리밸런스 중에는 메시지 소비가 일시 중지될 수 있기 때문에, 리밸런스 시간을 최적화하는 것이 중요합니다.

#### 2-3-8 레플리케이션
- 레플리케이션은 Kafka에서 데이터의 내구성과 고가용성을 보장하는 중요한 기능입니다.
- 각 파티션은 복제본을 여러 브로커에 저장하여 하나의 브로커에 장애가 발생해도 데이터 유실을 방지할 수 있습니다.
- 복제 비율을 설정하여 복제본 수를 조정할 수 있으며, 이는 클러스터의 내구성을 높입니다.

![image](https://github.com/user-attachments/assets/3d6583a8-1d87-49fb-aeb6-942f5908c11c)

#### 2-3-9 Consumer Group
- Consumer Group은 여러 Consumer가 같은 토픽의 메시지를 분산 처리하는 방식입니다.
- 각 Consumer는 파티션별로 메시지를 처리하며, 각 Consumer Group 내에서 한 파티션의 메시지는 한 Consumer만 처리하도록 보장합니다.
- 이를 통해 병렬 처리가 가능하고, 메시지 처리 성능이 향상됩니다.

# 4. ✅ 해결 방안

### 4-1 변경 전 방식

```java
    /**
     * 결제가 성공한 주문에 대해 주문 상태를 성공 상태로 변경합니다.
     */
    @Transactional
    public void success(long orderId) {
        OrderEvent.OrderCompleted event = OrderEvent.OrderCompleted.from(order, orderItem);
        // 이벤트 발행
        orderEventPublisher.publish(event);
    }
```

```java
    /**
     * 이벤트 발행 인터페이스
     */
    public interface OrderEventPublisher {

        void publish(OrderEvent.OrderCompleted event);
    }
```

```java
    /**
     * Spring ApplicationEventPublisher를 사용하여 이벤트 발행 
     */
    @Component
    @RequiredArgsConstructor
    public class OrderEventSpringPublisher implements OrderEventPublisher {

        private final ApplicationEventPublisher eventPublisher;

        @Override
        public void publish(OrderEvent.OrderCompleted event) {
            eventPublisher.publishEvent(event);
        }
    }
```

```java
    /**
     * 이벤트 수신 후 외부 플랫폼에 데이터를 전송 
     */
    @Component
    @RequiredArgsConstructor
    public class OrderEventListener {

        private final EventFlowManager eventFlowManager;
        private final OrderService orderService;
        private final OrderExternalClient orderExternalClient;

        @Async
        @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
        public void sendOrderData(OrderEvent.OrderCompleted event) {
            // 외부 플랫폼 데이터 전송
            orderExternalClient.sendOrder(event);
        }
    }
```

### 4-2 변경 후 방식
```java
    /**
     * Kafka를 사용하여 주문 완료 이벤트를 발행 
     */
    @Component
    @RequiredArgsConstructor
    public class OrderEventKafkaPublisher implements OrderEventPublisher {

        private final KafkaTemplate<String, Object> kafkaTemplate;

        @Override
        public void publish(OrderEvent.OrderCompleted event) {
                kafkaTemplate.send("order-completed", String.valueOf(event.getId()), event);
        }
    }
```
```java
    /**
     * Kafka에서 주문 완료 메시지를 소비하여 외부 플랫폼에 데이터 전송 
     */
    @Component
    @RequiredArgsConstructor
    public class OrderEventListener {

        private final EventFlowManager eventFlowManager;
        private final OrderService orderService;
        private final OrderExternalClient orderExternalClient;

        @KafkaListener(topics = "order-completed", groupId = "e-commerce")
        public void sendOrderDataByKafka(OrderEvent.OrderCompleted event, Acknowledgment ack) {
            // 외부 플랫폼 데이터 전송
            orderExternalClient.sendOrder(event);

            ack.acknowledge();
        }
    }
```
- DIP를 지키면서 Kafka를 사용하는 구조로 변경하는 과정은 도메인 계층을 변경하지 않고, 인프라 구현체만 변경하는 방식으로 이루어졌습니다.
- 구체적으로, 도메인 계층(서비스 계층)은 여전히 OrderEventPublisher 인터페이스에 의존하며, Kafka 기반의 메시징 시스템을 구현하는 부분은 OrderEventKafkaPublisher로 변경되었습니다. 이렇게 추상화된 인터페이스를 사용함으로써, 서비스 계층은 구체적인 메시징 구현체에 의존하지 않게 되어 유연성과 확장성을 유지할 수 있습니다.
- 따라서, Kafka로의 전환은 인프라 계층에서만 이루어졌고, 도메인 계층의 로직에는 변경이 없었습니다. 이를 통해 시스템은 유연하게 확장할 수 있으며, 메시징 시스템을 쉽게 교체할 수 있는 구조를 유지하게 되었습니다.

# 5. 🏁 결론

- Kafka로의 전환은 유연성과 확장성을 강화할 수 있었고, 실시간 주문 처리 시스템에서 빠르고 안정적인 데이터 전송을 가능하게 했습니다.
- 결론적으로, Kafka는 대규모 시스템에서 성능, 확장성, 내구성을 요구하는 환경에 매우 적합한 메시징 시스템으로, 이를 통해 시스템의 효율성과 유연성을 크게 향상시킬 수 있었습니다.
