# 1. 📌 목적

## 왜 MSA로 전환해야 하는가?
### 이유
- 서비스의 수요가 많아지고 트래픽이 증가함에 따라, 하나의 단일 서비스에서 모든 작업을 처리하기가 점점 어려워집니다.<br>이는 도메인의 복잡성 증가뿐만 아니라, 서버의 스레드 풀, 데이터베이스의 커넥션, 메모리,디스크 용량 등 여러 요소에서 한계에 부딪히기 때문입니다. 결국, 시스템이 커질수록 성능 저하와 확장성의 한계가 나타나며, 단일 장애점이 발생할 위험이 커집니다.

### 1-1 시스템 확장성 향상
- 기존 모놀리식 아키텍처: 단일 애플리케이션으로 모든 기능을 처리하는 기존 아키텍처는 시스템이 커짐에 따라 스케일링이 어려워지고, 유지 보수 및 배포가 복잡해집니다. 특히 단일 서비스에서 여러 도메인을 처리하다 보면, 서비스 간 결합도가 증가하고, 트랜잭션 관리가 복잡해지는 문제가 발생합니다.
- MSA 전환: MSA는 각 도메인을 독립된 서비스로 분리하여 확장성을 개선하고, 서비스를 독립적으로 배포, 개발할 수 있는 유연성을 제공합니다. 각 서비스는 자율적인 배포가 가능해져 시스템의 유지 보수성과 확장성이 대폭 향상됩니다.

### 1-2 트랜잭션 처리 및 데이터 일관성
- 모놀리식 시스템에서의 트랜잭션: 기존 시스템에서는 하나의 트랜잭션 내에서 모든 도메인 작업을 처리하지만, MSA에서는 트랜잭션을 여러 서비스에 걸쳐 관리해야 하므로 분산 트랜잭션이 필요합니다.
- MSA 전환 후 트랜잭션 처리: MSA 환경에서는 SAGA 패턴, 이벤트 기반 아키텍처 등을 사용하여 분산 트랜잭션을 관리하고, 데이터 일관성을 보장할 수 있습니다. 이를 통해 서비스 간의 의존성을 줄이고, 각 서비스의 독립성을 강화할 수 있습니다.

### 1-3 서비스 간 독립성 및 유연성
- 서비스 분리: 각 도메인 서비스를 독립적인 마이크로서비스로 분리하면, 서비스가 고립되어 기능 추가나 수정이 특정 서비스에만 영향을 미칩니다. 이는 서비스의 변경 사항이 다른 서비스에 미치는 영향을 최소화하고, 배포 주기를 줄여 더 빠른 개발 및 배포가 가능해집니다.
- 독립적 배포: 각 서비스는 독립적으로 배포될 수 있기 때문에, 하나의 서비스가 실패해도 전체 시스템의 가용성에 미치는 영향을 최소화할 수 있습니다.

### 1-4 시스템 장애 복원력 강화
- 단일 장애점(Single Point of Failure): 모놀리식 시스템에서는 하나의 서비스 장애가 전체 시스템의 장애를 초래할 수 있습니다.
- MSA 전환 후 복원력 강화: MSA 환경에서는 각 서비스가 독립적으로 운영되므로, 서비스 장애 시 다른 서비스에 영향을 미치지 않도록 할 수 있습니다. 장애 격리가 가능하고, 복원력이 강화됩니다.

# 2. 🔍 도메인 분리

- MSA(Microservice Architecture)로 전환하는 과정에서 도메인 분리 및 배포 단위를 결정하는 것은 중요한 설계 단계입니다. 배포 단위는 독립적인 도메인 배포 구성을 중심으로 설계해야 하며, 이를 통해 시스템의 확장성, 유지보수성, 독립적인 서비스 배포가 가능해집니다.

### 2-1 도메인 분리 기준

#### 2-1-1 비즈니스 로직
- 도메인은 핵심 비즈니스 영역에 따라 분리됩니다. 예를 들어, 주문, 결제, 상품 등의 각기 다른 비즈니스 프로세스를 독립적인 도메인으로 정의합니다.

#### 2-1-2 서비스의 독립성
- 각 도메인은 독립적으로 배포, 확장 및 업데이트가 가능해야 하며, 다른 도메인에 대한 의존성을 최소화합니다.

#### 2-1-3 Bounded Context
- 각 도메인은 Bounded Context를 기반으로 분리됩니다. 하나의 도메인 내에서 사용하는 용어와 개념은 다른 도메인에서 사용하는 것과 구분되며, 이로 인해 도메인 간의 혼동을 방지할 수 있습니다.

![image](https://github.com/user-attachments/assets/1c5cf573-7371-458d-8c31-37957da2b419)

# 3. 🧠 분석

### 3-1 트랜잭션 처리 방법

- 기존 트랜잭션

![image](https://github.com/user-attachments/assets/80d07d28-929c-4de3-af3a-804e22636dc5)

- MSA 환경 트랜잭션

![image](https://github.com/user-attachments/assets/73619196-14e3-4b88-892b-0543bb67b26a)

### 3-2 MSA 환경에서 트랜잭션 문제 해결 방법

- MSA 환경에서는 각 서비스가 독립적으로 운영되므로 분산 트랜잭션을 관리 해야합니다. 트랜잭션을 처리하기 위한 주요 방식으로 2PC (Two-Phase Commit)와 SAGA 패턴이 있습니다. 이 두 가지 방법은 분산 환경에서 데이터의 일관성을 유지하면서 트랜잭션을 처리하는 데 사용됩니다.

#### 3-2-1 2PC (Two-Phase Commit)
- 2PC는 분산 트랜잭션에서 데이터를 처리하는 두 단계의 절차로 구성된 프로토콜입니다.
- 1단계: 준비 단계 (Prepare phase): 트랜잭션을 실행하는 각 서비스는 자신의 트랜잭션을 준비하고, 커밋할 준비가 되었는지 확인합니다. 각 서비스는 준비 완료 상태를 반환합니다.
- 2단계: 커밋/롤백 단계 (Commit/Rollback phase): 모든 서비스가 준비 완료 상태를 반환하면, 트랜잭션을 커밋합니다. 하나라도 준비되지 않거나 실패하면, 모든 서비스가 롤백합니다.

1. 장점
- 강력한 일관성: 모든 트랜잭션이 성공적으로 커밋되거나 모두 롤백됩니다.

2. 단점
- 성능 문제: 각 서비스가 동기적으로 진행되어야 하므로 성능에 영향을 미칠 수 있습니다.
- 단일 장애점(Single Point of Failure): 중간에 장애가 발생할 경우 전체 트랜잭션이 롤백되며, 이는 시스템의 가용성을 낮출 수 있습니다.
- 대기 시간: 분산 환경에서 각 서비스 간 네트워크 지연이 발생할 수 있어 대기 시간이 길어질 수 있습니다.

#### 3-2-2 SAGA 패턴

##### 3-2-2-1 Orchestration-based SAGA

![image](https://github.com/user-attachments/assets/53aad9ca-27ee-4f91-b4e1-6337d1a471b6)

- 중앙 오케스트레이터가 트랜잭션을 관리하고, 각 서비스에 트랜잭션을 실행하라는 명령을 내립니다. 실패 시 오케스트레이터가 보상 트랜잭션을 처리합니다.

1. 장점
- 중앙 집중식 제어: 중앙 오케스트레이터가 트랜잭션을 관리하고 모든 서비스에 명령을 내리기 때문에, 트랜잭션의 흐름을 명확하게 제어하고 추적할 수 있습니다.
- 오류 처리 용이: 실패 시 오케스트레이터가 보상 트랜잭션을 직접 처리하므로, 오류 처리 및 트랜잭션 관리가 비교적 간단하고 명확합니다.

2. 단점
- 중앙 집중식 의존성: 모든 서비스가 중앙 오케스트레이터에 의존하므로, 오케스트레이터의 장애가 전체 시스템에 영향을 미칠 수 있습니다.
- 확장성 제약: 중앙 오케스트레이터가 모든 트랜잭션을 관리하므로, 시스템이 확장될수록 오케스트레이터의 부담이 커질 수 있습니다.

##### 3-2-2-2 Choreography-based SAGA
- 각 서비스가 이벤트를 통해 트랜잭션을 처리하고, 이전 서비스의 성공 또는 실패에 따라 보상 트랜잭션을 수행합니다. 서비스 간의 협력으로 이루어집니다.

1. 장점
- 서비스 간 독립성: 각 서비스는 자체적으로 트랜잭션을 처리하고, 다른 서비스와의 상호작용은 이벤트를 통해 이루어지므로, 서비스 간의 결합도가 낮습니다.
- 분산된 관리: 중앙 집중식 관리가 필요 없기 때문에 시스템의 복잡성을 줄이고, 각 서비스가 자율적으로 트랜잭션을 처리합니다.

2. 단점
- 이벤트 흐름 추적 어려움: 각 서비스가 독립적으로 트랜잭션을 처리하므로, 트랜잭션 흐름을 중앙에서 추적하기 어려운 경우가 많습니다. 이로 인해 문제 발생 시 원인 파악이 어려울 수 있습니다.
- 복잡한 오류 처리: 실패 시 각 서비스가 보상 트랜잭션을 처리하기 때문에, 보상 로직이 제대로 작동하지 않으면 데이터 불일치가 발생할 수 있습니다.

# 4. ✅ 해결 방안

- 주문을 예시로 들겠습니다. 현재 주문 요청 상황에서는 트랜잭션 흐름을 명확하게 제어하는 것이 중요하므로, 오케스트레이션 패턴이 더 적합하다고 판단했습니다. 그러나 파사드를 완전히 제거하는 부분에 있어서는 Choreography 패턴이 더 적합해 보였고, 각 서비스가 독립적으로 이벤트를 처리하면서 서비스 간의 결합도를 줄이는 방식이 더 유리하다고 생각하여 Choreography 패턴으로 설계를 진행했습니다.

![image](https://github.com/user-attachments/assets/349ee243-7231-49f2-8154-b0d07b4d1e61)

- (1) 현재 설계에서는 Choreography 패턴을 사용하여 쿠폰 사용과 재고 차감을 비동기로 병렬 처리하고 있습니다. 실패 시 보상 트랜잭션을 처리하기 위해 이벤트 플로우를 설계하여 레디스에 상태를 저장하고 있습니다. 이를 통해 비동기 처리의 순서와 상태를 추적하며, 실패 시 적절한 보상 트랜잭션을 실행할 수 있도록 보완하였습니다.

```java
public enum OrderEventFlow {

    @Getter
    @RequiredArgsConstructor
    public enum Create implements EventFlow {

        ORDER_CREATED(100),
        COUPON_APPLIED(200),
        STOCK_DECREASED(300),
        ORDER_STATUS_CHANGED(400),
}

@Getter
@RequiredArgsConstructor
public enum EventFlowState {

    /**
     * 미정
     */
    INDETERMINATE(0),

    /**
     * 성공
     */
    SUCCESS(1),

    /**
     * 실패
     */
    FAILED(-1),
}

```

```java
    @Transactional
    public OrderInfo.OrderSummary order(OrderCommand.Detail command) {

        List<OrderCommand.Item> items = command.getItems();

        // 저장
        Order savedOrder = orderRepository.saveOrder(order);

        // 주문 요청 이벤트 발행
        OrderEvent.CreateOrder event = OrderEvent.CreateOrder.from(savedOrder, items);

        // 이벤트 플로우 저장
        String eventFlowKey = "OrderCreatedEvent:%s".formatted(savedOrder.getId());
        Stream.of(OrderEventFlow.Create.values()).forEach(flow ->
                eventFlowManager.save(eventFlowKey, flow, EventFlowState.INDETERMINATE));

        orderEventPublisher.publish(event);

}
```
- (2) 주문 요청 이벤트를 발행합니다.

```java
@Component
@RequiredArgsConstructor
public class OrderEventSpringPublisher implements OrderEventPublisher {

    private final ApplicationEventPublisher eventPublisher;

    @Override
    public void publish(OrderEvent.CreateOrder event) {
        eventPublisher.publishEvent(event);
    }
}
```

- 쿠폰 사용

```java
@Component
@RequiredArgsConstructor
public class CouponEventListener {

    private final CouponService couponService;

    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void useCoupon(OrderCreatedEvent.Success event) {
        // 이벤트 플로우 상태 변경
        eventFlowManager.save(event.getEventFlowKey(), OrderEventFlow.Create.ORDER_CREATED, EventFlowState.SUCCESS);

        couponService.use(CouponCommand.Use.of(event.getOrderId(), userCouponIds));

    }


}
```

- 재고 차감

```java
@Component
@RequiredArgsConstructor
public class ProductEventListener {

    private final ProductService productService;
    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void decreaseStock(OrderCreatedEvent.Success event) {
        // 이벤트 플로우 상태 변경
        eventFlowManager.save(event.getEventFlowKey(), OrderEventFlow.Create.ORDER_CREATED, EventFlowState.SUCCESS);

        productService.decreaseStockQuantity(ProductCommand.DecreaseStock.of(optionStocks));

    }
}
```
- (3) 쿠폰 사용, 재고 차감 이벤트를 발행하면 주문 상태 변경 컨슈머가 진행됩니다.<br>AFTER_COMPLETION으로 설정한 이유는 실패든 성공이든 일관성을 보장하기 위해 해당 컨슈머를 진행하여 데이터의 일관성과 중복 처리를 보장합니다. 이렇게 함으로써, 이벤트가 여러 번 처리 되더라도 시스템의 상태 변화가 일관되게 유지되며, 트랜잭션 처리 후 최종 상태가 동일하게 보장됩니다.<br>그 후에 쿠폰 사용, 재고 차감이 모두 성공했다는 검증을 통과 해야 주문 완료가 진행 됩니다.

```java
@Component
@RequiredArgsConstructor
public class OrderEventListener {

    private final EventFlowManager eventFlowManager;
    private final OrderService orderService;

    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMPLETION)
    public void changeOrderStatusAsCreated(CouponUseEvent.Success event) {
        eventFlowManager.save(event.getEventFlowKey(), OrderEventFlow.Create.COUPON_APPLIED, EventFlowState.SUCCESS);

        orderService.waitForPayment(event.getOrderId());
    }
}

    @Transactional
    public void waitForPayment(long orderId) {
        String eventFlowKey = "OrderCreatedEvent:%s".formatted(orderId);
        Map<OrderEventFlow.Create, EventFlowState> stateMap = eventFlowManager.getAllStates(eventFlowKey, OrderEventFlow.Create::from);

        // 쿠폰 사용, 재고 차감 모두 성공시 다음 스텝 진행
        if (
                Objects.equals(stateMap.get(OrderEventFlow.Create.COUPON_APPLIED), EventFlowState.SUCCESS)
                        && Objects.equals(stateMap.get(OrderEventFlow.Create.STOCK_DECREASED), EventFlowState.SUCCESS)
        ) {
            Order order = orderRepository.findOrderById(orderId)
                    .orElseThrow(() -> new BusinessException(BusinessError.ORDER_NOT_FOUND));

            order.waitForPayment();

            orderRepository.saveOrder(order);
            orderEventPublisher.publish(OrderPaymentWaitedEvent.Success.from(eventFlowKey, orderId));
        }


    }

```

- (4) 주문 완료 컨슈머 진행 하여 이벤트 플로우 마지막 상태 저장하고 종료 합니다.

```java
@Component
@RequiredArgsConstructor
public class OrderEventListener {
    private final EventFlowManager eventFlowManager;

    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void sendOrderStatusAsPaymentWaited(OrderPaymentWaitedEvent.Success event) {
        // 이벤트 플로우 마지막 상태 저장
        eventFlowManager.save(event.getEventFlowKey(), OrderEventFlow.Create.ORDER_STATUS_CHANGED, EventFlowState.SUCCESS);
        log.info("waiting for payment: {}", event);
    }
}
```

# 5. ⚠️ 한계점 및 고민
#### 5-1 보상 트랜잭션의 안정성
- 쿠폰 사용이나 재고 차감과 같은 트랜잭션에서 실패했을 때, 이를 보상하는 트랜잭션이 성공적으로 이루어지지 않으면 데이터 일관성에 문제가 발생할 수 있습니다. 이를 해결하기 위해 보상 트랜잭션의 정확성과 신뢰성을 높이는 방법에 대한 지속적인 개선이 필요합니다.

#### 5-2 이벤트 플로우를 통한 상태 추적
- 이벤트 플로우를 통한 상태 추적은 보상 트랜잭션 관리를 위해 필요하지만, 이를 효율적으로 관리하는 방법에 대한 고민이 여전히 남아 있습니다. 이벤트가 여러 번 처리되는 경우, 상태 추적을 통해 어떤 트랜잭션이 실패했는지 파악하고 보상 트랜잭션을 실행할 수 있지만, 중복 처리나 상태 불일치 문제를 해결하는 과정에서 복잡성이 증가할 수 있습니다.
- 이벤트 플로우의 상태 추적과 보상 트랜잭션을 효율적이고 안정적으로 관리하는 방안을 추가적으로 고민하고 구현해야 할 것 같습니다.

# 6. 🏁 결론
- 이번 설계를 통해 이벤트 기반 시스템과 비동기 처리를 사용하여 주문 처리 과정에서 발생할 수 있는 트랜잭션을 관리하는 방법을 개선했습니다. Choreography 패턴을 적용하여 서비스 간의 독립성을 유지하며, 이벤트 플로우를 통해 상태 추적 및 보상 트랜잭션을 적절하게 처리할 수 있게 되었습니다. 또한, AFTER_COMPLETION으로 설정된 주문 상태 변경을 통해 멱등성을 보장하고, 데이터의 일관성을 유지하며, 이벤트가 여러 번 처리되더라도 시스템의 상태 변화가 일관되게 유지되도록 했습니다.

- 복잡한 보상 트랜잭션 관리와 서비스 간 의존성 문제, 보상 트랜잭션의 안정성 등에 대한 고민은 여전히 남아있습니다. 향후에는 보상 트랜잭션을 더욱 안정적으로 처리할 수 있는 방법과 서비스 간 이벤트 처리 순서를 보장하는 방법을 추가적으로 개선해야 할 필요가 있습니다.

- 이 과정에서 Kafka와 같은 메시징 시스템을 적용하면 더 나은 방향으로 설계를 개선할 수 있을 것 같습니다. Kafka를 사용하면 이벤트 처리 순서를 보장하고, 서비스 간 메시지 전송의 안정성을 높일 수 있다고 생각합니다. 특히, 비동기 처리에서 발생할 수 있는 이벤트 중복 처리나 실패 시 재처리를 보다 효율적으로 관리할 수 있어, 시스템의 신뢰성과 확장성을 더욱 강화할 수 있을거 같습니다.

