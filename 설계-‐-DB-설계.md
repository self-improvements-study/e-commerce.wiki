## ERD

```mermaid
erDiagram
    
    USER ||--o{ ORDER : "주문함"
    USER ||--o{ POINT : "포인트 보유"
    USER ||--o{ USER_COUPON : "쿠폰 보유"
    
    ORDER ||--o{ ORDER_ITEM : "주문 포함"
    ORDER ||--o{ PAYMENT : "결제 포함"
    
    PRODUCT ||--o{ ORDER_ITEM : "상품 포함"
    PRODUCT ||--o{ PRODUCT_OPTION : "옵션 포함"
    PRODUCT_OPTION ||--|| STOCK : "재고 관리"
    
    COUPON ||--o{ USER_COUPON : "사용 가능"
    COUPON ||--o{ ORDER_ITEM : "쿠폰 적용"
    
    POINT ||--o{ POINT_HISTORY : "이력 기록"
    
    USER {
        int user_id PK "사용자 ID"
        string nickName "닉네임"
        datetime created_at "생성일시"
        datetime updated_at "수정일시"
    }
    
    ORDER {
        int order_id PK "주문 ID"
        int user_id FK "사용자 ID"
        string order_number "주문 번호"
        datetime order_date "주문일자"
        string status "주문 상태"
        float total_price "총 금액"
        datetime created_at "생성일시"
        datetime updated_at "수정일시"
    }
    
    ORDER_ITEM {
        int order_item_id PK "주문 상품 ID"
        int order_id FK "주문 ID"
        int product_id FK "상품 ID"
        string product_name "상품명 (주문 당시)"
        float original_price "원가격 (주문 당시)"
        float discounted_price "할인가격"
        int quantity "수량"
        int coupon_id FK "쿠폰 ID"
        datetime created_at "생성일시"
        datetime updated_at "수정일시"
    }
    
    PAYMENT {
        int payment_id PK "결제 ID"
        int order_id FK "주문 ID"
        float amount "결제 금액"
        datetime payment_date "결제일자"
        datetime created_at "생성일시"
        datetime updated_at "수정일시"
    }
    
    PRODUCT {
        int product_id PK "상품 ID"
        string product_code "상품 코드"
        string name "상품명"
        float price "가격"
        datetime created_at "생성일시"
        datetime updated_at "수정일시"
    }
    
    PRODUCT_OPTION {
        int option_id PK "옵션 ID"
        int product_id FK "상품 ID"
        string size "사이즈"
        string color "색상"
        datetime created_at "생성일시"
        datetime updated_at "수정일시"
    }
    
    STOCK {
        int stock_id PK "재고 ID"
        int option_id FK "옵션 ID"
        int quantity "수량"
        datetime created_at "생성일시"
        datetime updated_at "수정일시"
    }
    
    COUPON {
        int coupon_id PK "쿠폰 ID"
        string code "쿠폰 코드"
        float discount "할인 금액"
        datetime expiration_date "만료일"
        datetime created_at "생성일시"
        datetime updated_at "수정일시"
    }
    
    USER_COUPON {
        int user_coupon_id PK "사용자 쿠폰 ID"
        int user_id FK "사용자 ID"
        int coupon_id FK "쿠폰 ID"
        datetime issued_date "발급일자"
        boolean used "사용 여부"
        datetime created_at "생성일시"
        datetime updated_at "수정일시"
    }
    
    POINT {
        int point_id PK "포인트 ID"
        int user_id FK "사용자 ID"
        float balance "잔액"
        datetime created_at "생성일시"
        datetime updated_at "수정일시"
    }
    
    POINT_HISTORY {
        int point_history_id PK "포인트 이력 ID"
        int point_id FK "포인트 ID"
        float amount "변경 금액"
        datetime transaction_date "거래 일자"
        string type "거래 유형"
        datetime created_at "생성일시"
        datetime updated_at "수정일시"
    }

```