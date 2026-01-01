# 송금 서비스 API 명세

## 공통 사항

- Base URL  
  ```
  http://localhost:8080
  ```

- 모든 응답은 공통 래퍼 `RsData<T>` 형태로 반환됩니다.

### 공통 응답 포맷

```json
{
  "data": {}
}
```

에러 발생 시:

```json
{
  "code": "INTERNAL_ERROR",
  "message": "internal error"
}
```

---

## Accounts API

### 1. 계좌 등록

**POST** `/accounts`

#### Request Body
```json
{
  "accountNo": "123-456"
}
```

#### Response
```json
{
    "data": {
      "accountId": 1,
      "accountNo": "123-456"
    }
}
```

---

### 2. 계좌 삭제 (소프트 삭제)

**DELETE** `/accounts/{accountNo}`

#### Path Variable
- `accountNo` : 계좌 번호

#### Response
```json
{
    "data": null
}
```

---

### 3. 입금

**POST** `/accounts/{accountNo}/deposit`

#### Request Body
```json
{
  "amount": 100000
}
```

#### Response
```json
{
    "data": {
        "accountId": 1,
        "accountNo": "123-456",
        "balance": 100000
    }
}
```

---

### 4. 출금

**POST** `/accounts/{accountNo}/withdraw`

- 출금 일 한도: **1,000,000원**

#### Request Body
```json
{
  "amount": 50000
}
```

#### Response
```json
{
    "data": {
        "accountId": 1,
        "accountNo": "123-456",
        "balance": 50000
    }
}
```

---

### 5. 잔액 조회

**GET** `/accounts/{accountNo}/balance`

#### Response
```json
{
    "data": {
        "accountId": 1,
        "accountNo": "123-456",
        "balance": 50000
    }
}
```

---

## Remittances API (이체)

### 6. 이체 (송금)

**POST** `/remittances`

- 수수료: **이체 금액의 1%**
- 이체 일 한도: **3,000,000원**

#### Request Body
```json
{
  "fromAccountNo": "123-456",
  "toAccountNo": "789-000",
  "amount": 100000
}
```

#### Response
```json
{
    "data": {
        "fromAccountId": 1,
        "fromAccountNo": "123-456",
        "toAccountId": 2,
        "toAccountNo": "789-000",
        "amount": 100000,
        "fee": 1000,
        "fromBalance": 89000,
        "toBalance": 100000
    }
}
```

---

## Transactions API (거래내역 조회)

### 7. 거래내역 최신순 조회

**GET** `/accounts/{accountNo}/transactions`

#### Query Parameter
- `size` (optional, default = 20)

#### Response
```json
{
    "data": [
        {
            "id": 10,
            "type": "TRANSFER_OUT",
            "counterpartyAccountId": 2,
            "amount": 100000,
            "feeAmount": 1000,
            "occurredAt": "2026-01-01T12:25:31.028702Z",
            "balanceAfter": 89000
        }
    ]
}
```

- 최신 거래부터 정렬되어 반환됩니다.

---

## 참고

- Swagger UI  
  ```
  http://localhost:8080/swagger-ui/index.html
  ```

- SpringDoc OpenAPI 기반 자동 문서 제공