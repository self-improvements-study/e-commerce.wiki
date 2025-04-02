# e-커머스 서비스 API 명세

## 1. 포인트
### 1-1 포인트 조회

[개요]  
설명: 사용자의 현재 보유 포인트를 조회

[요청 정보]

- HTTP Method: GET
- URL: /api/v1/points/{userId}
- Path Variable

Key | Type | Description
-- | -- | -- 
userId | Long| 사용자 ID

[응답 정보]

Response

```
{
  "code": 200,
  "message": "성공",
  "data": {
    "balance": 15000
  }
}
```
---
### 1-2 포인트 충전

[개요]  
설명: 사용자가 포인트를 충전

[요청 정보]

- HTTP Method: POST
- URL: /api/v1/points/charge
- Request Body

Key | Type | Description
-- | -- | --
userId | Long | 사용자 ID
amount | Long | 충전할 포인트

[응답 정보]

Response

```
{
  "code": 200,
  "message": "포인트 충전 성공",
  "data": {
    "balance": 20000
  }
}
```
---
### 1-3 포인트 내역 조회

[개요]  
설명: 사용자의 포인트 거래 내역을 조회

[요청 정보]

- HTTP Method: GET
- URL: /api/v1/points/history/{userId}
- Path Variable

Key | Type | Description
-- | -- | --
userId | Long | 사용자 ID

[응답 정보]

Response

```
{
  "code": 200,
  "message": "성공",
  "data": [
    {
      "pointHistoryId": 1,
      "type": "CHARGE",
      "amount": 10000,
      "date": "2024-04-02T10:15:30"
    },
    {
      "pointHistoryId": 2,
      "type": "USE",
      "amount": -5000,
      "date": "2024-04-03T12:30:45"
    }
  ]
}
```
---
## 2. 상품
### 2-1 상품 조회

[개요]  
설명: 상품 정보를 조회

[요청 정보]

- HTTP Method: GET
- URL: /api/v1/products/{productId}
- Path Variable

Key | Type | Description
-- | -- | --
productId | Long | 상품 ID

[응답 정보]

Response

```
{
  "code": 200,
  "message": "성공",
  "data": {
    "productId": 1,
    "name": "노트북",
    "price": 1200000,
    "stock": 10
  }
}
```
---
### 2-2 판매 우수 상품 조회

[개요]  
설명: 가장 많이 판매된 우수 상품을 조회

[요청 정보]

- HTTP Method: GET
- URL: /api/v1/products/top-sellers

[응답 정보]

Response

```
{
  "code": 200,
  "message": "성공",
  "data": [
    {
      "productId": 1,
      "name": "스마트폰",
      "soldCount": 150
    },
    {
      "productId": 2,
      "name": "태블릿",
      "soldCount": 120
    }
  ]
}
```
---
## 3. 주문
### 3-1 상품 주문

[개요]  
설명: 사용자가 상품을 주문

[요청 정보]

- HTTP Method: POST
- URL: /api/v1/orders
- Request Body

Key | Type | Description
-- | -- | --
userId | Long | 사용자 ID
productId | Long | 상품 ID
quantity | int | 주문 수량

[응답 정보]

Response

```
{
  "code": 200,
  "message": "성공",
  "data": {
    "orderId": 12345,
    "status": "CONFIRMED"
  }
}
```
---
### 3-2 주문 내역 조회

[개요]  
설명: 사용자의 주문 내역을 조회

[요청 정보]

- HTTP Method: GET
- URL: /api/v1/orders/{userId}
- Path Variable

Key | Type | Description
-- | -- | --
userId | Long | 사용자 ID

[응답 정보]

Response

```
{
  "code": 200,
  "message": "성공",
  "data": [
    {
      "orderId": 12345,
      "productId": 1,
      "quantity": 2,
      "status": "DELIVERED"
    }
  ]
}
```
---
## 4. 결제
### 4-1 주문 결제

[개요]  
설명: 사용자의 주문 결제 처리

[요청 정보]

- HTTP Method: POST
- URL: /api/v1/payments
- Request Body

Key | Type | Description
-- | -- | --
orderId | Long | 주문 ID
amount | Long | 결제 금액

[응답 정보]

Response

```
{
  "code": 200,
  "message": "결제 성공",
  "data": {
    "paymentId": 98765,
    "status": "PAID"
  }
}
```
---
## 5. 쿠폰
### 5-1 쿠폰 발급

[개요]  
설명: 사용자가 쿠폰을 발급받음

[요청 정보]

- HTTP Method: POST
- URL: /api/v1/coupons
- Request Body

Key | Type | Description
-- | -- | --
userId | Long | 사용자 ID
couponCode | String | 쿠폰 코드

[응답 정보]

Response

```
{
  "code": 200,
  "message": "쿠폰 발급 성공"
}
```
---
### 5-2 유저 쿠폰 조회

[개요]  
설명: 사용자의 보유 쿠폰을 조회

[요청 정보]

- HTTP Method: GET
- URL: /api/v1/coupons/{userId}
- Path Variable

Key | Type | Description
-- | -- | --
userId | Long | 사용자 ID

[응답 정보]

Response

```
{
  "code": 200,
  "message": "성공",
  "data": [
    {
      "couponId": 1,
      "couponCode": "DISCOUNT10",
      "status": "ACTIVE"
    }
  ]
}
}
```
