## 어떤 데이터들이 필요한가?

- **Payment Event**: 결제를 요구하며 식별하는 데이터
- **Payment Order**: 실제 결제 대상

'+' 결제 승인에 문제가 발생했을 때 해결하기 위한 Audit Log 와 같은 데이터가 필요해보임
'+' 결제 주문의 상태를 추적할 수 있도록 하는 Payment Order History도 추가

## Payment Event 

| Column | Type | Description                                                                    |
|--------|------|--------------------------------------------------------------------------------|
| id | BIGINT, PK, AUTO INCREMENT | 결제 이벤트 고유 식별자                                                                  |
| buyer_id | BIGINT | 구매자 식별자                                                                        |
| is_payment_done | BOOLEAN | 결제가 완료되었는지 여부                                                                  |
| payment_key | VARCHAR, UNIQUE | PSP에서 생성한 결제 식별자                                                               |
| order_id | VARCHAR, UNIQUE | 결제를 구분해주는 주문 식별자, 결제 진행시 PSP에 전달, 결제 취소나 조회에서 추가사용                             |
| type | ENUM | 결제 유형 (e.g. 일반 결제, 자동 결제, bankpay 등)                                           |
| order_name | VARCHAR | 결제 주문 이름                                                                       |
| method | ENUM | 결제 방법 (e.g. 카드 결제, 간편 결제, 휴대폰 등)                                               |
| psp_raw_data | JSON | PSP로부터 받은 원시 데이터 - 지금은 tosspayment에서 받은 응답데이터, (나중에는, 거래분석, 환불처리, 고객문의에 사용가능함) |
| created_at | DATETIME | 생성된 시각                                                                         |
| updated_at | DATETIME | 업데이트된 시각                                                                       |
| approved_at | DATETIME | 결제 승인된 시각                                                                      |

## Payment Order 

| Column | Type | Description                                                                       |
|--------|------|-----------------------------------------------------------------------------------|
| id | BIGINT, PK, AUTO INCREMENT | 결제 주문 고유 식별자                                                                      |
| payment_event_id | BIGINT, FK | Payment Event를 참조하는 식별자                                                           |
| seller_id | BIGINT | 판매자 식별자                                                                           |
| product_id | BIGINT | 제품 식별자                                                                            |
| order_id | VARCHAR | 결제를 구분해주는 주문 식별자 - Payment Event 에 있는데도 여기도 있는이유는 해당 id로 검색이 빈번하기 때문(매번 조인은 적당치 않음) |
| amount | DECIMAL | 결제 금액                                                                             |
| payment_order_status | ENUM | 결제 주문 상태 (e.g. NOT_STARTED, EXECUTING, SUCCESS, FAILURE, UNKOWN)                  |
| ledger_updated | BOOLEAN | 장부 업데이트 여부                                                                        |
| wallet_updated | BOOLEAN | 지갑 업데이트 여부                                                                        |
| failed_count | TINYINT | 결제 실패 카운트                                                                         |
| threshold | TINYINT | 결제 실패 허용 임계값                                                                      |
| created_at | DATETIME | 생성된 시각                                                                            |
| updated_at | DATETIME | 업데이트된 시각                                                                          |

## Payment Order History

결제주문의 상태 변화를 기록하고 결제주기동안 발생하는 상태변화 추적해서 문제해결에 필요한 정보 제공

| Column | Type | Description |
|--------|------|-------------|
| id | BIGINT, PK, AUTO INCREMENT | 결제 주문 변경 이력 고유 식별자 |
| payment_order_id | BIGINT, FK | Payment Order를 참조하는 식별자 |
| previous_status | ENUM | 변경 전 결제 상태 |
| new_status | ENUM | 변경 후 결제 상태 |
| created_at | DATETIME | 생성된 시각 |
| changed_by | VARCHAR | 변경을 수행한 사용자 또는 시스템 식별자 |
| reason | VARCHAR | 상태 변경의 이유 |

