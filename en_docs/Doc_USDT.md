# 1. Integration Process

> 1. Complete business onboarding and confirm the relevant rates.
>
> 2. Contact operations to create the merchant number, secret key, merchant appId, product code, and apiUrl.
>
> 3. After development is completed, both parties will perform integration testing to verify that requests, reporting, and other information are complete.

# 2. MD5 Signature Algorithm

> 1. Exclude the `sign` field and parameters whose value is `null` or the empty string `""`. Sort the remaining parameters by name in ascending order. For the fields listed below, include numeric zero as `field=0` in the signing string.
>
> 2. Concatenate them in the format `key1=value1&key2=value2`.
>
> 3. Append the merchant secret key: `key1=value1&key2=value2...&key=merchant_secret_key`.
>
> 4. `sign=md5(the string assembled in the previous step)`. The signature result is a 32-character lowercase string.
>
> 5. For the signing key, please check Merchant Backend -> Basic Information, or contact our customer service.

| API context | Field | How to sign or verify zero |
| --- | --- | --- |
| Pay-in and payout order requests | `pay_code` | <span style="color:red;">Signed even when zero</span>. If omitted, include `pay_code=0` when signing. |
| Order query response (`QueryOrder`) | `success_time`, `trade_no`, `create_time` | <span style="color:red;">Signed even when zero</span>. |
| Payout callbacks, including retries and resends | `real_price` | <span style="color:red;">Signed even when zero</span>. Skip this field if the callback omits it. |
| Pay-in and payout order responses | `create_time` | <span style="color:red;">Signed even when zero</span>. |
| Pay-in and payout callbacks | `trade_no`, `nti_time`, `create_time` | <span style="color:red;">Signed even when zero</span>. |
| Pay-in callbacks | `real_price` | <span style="color:red;">Signed even when zero</span>. |

# 3. Notes

## 3.1 API Related
> 1. All APIs in this document use the standard HTTP protocol with POST requests. Both request and response `Content-type` are `application/json`, and the character encoding is unified as `UTF-8`.
>
> 2. The amount unit is <span style="color:red;">USDT (USDT)</span>. All amount fields in the API are passed as `USDT amount x100`.
>
> 3. The requesting IP must be whitelisted.
>
> 4. `user_ip` should collect the user's real IP whenever possible. If unavailable, leave it empty. Do not use a local IP such as `127.0.0.1`.

## 3.2 Callback Related
> 1. After successfully processing the callback, please return the text <span style="color:red;">`success`</span> without any additional characters. Otherwise, the system will continue to resend the order notification multiple times.
>
> 2. During asynchronous notification interaction, if the received response is not `success`, the notification will be considered failed, and retries will be sent periodically according to the following schedule: `1m`, `1m`, `4m`, `10m`, `10m`, `1h`, `2h`, `6h`, `15h`.
>
> 3. If `pay_notice_url` is empty, it will be considered that the merchant does not require a callback, and the system will not push notifications.

# 4. Pay-in Order API

(The order IP must be whitelisted by contacting us.)
Order URL: `https://{api_domain}/api/v1/payApi/CreatePayInOrder`

## 4.1 Pay-in Order Request Parameters

| Name             | Type   | Required  | Description                           |
|----------------|------|-----|------------------------------|
| trade_no       | int    | true  | Merchant number                          |
| app_id         | int    | true  | Merchant appId                     |
| pay_code <span style="color:red;">Signed even when zero</span>       | int    | true  | Product code, contact our operations team to obtain. If omitted or zero, include `pay_code=0` when signing. |
| pay_method     | string    | true  | Payment method, see the payment methods below                 |
| price          | int    | true  | Order amount, unit: USDT (USDT), integer, actual transmitted value is `USDT amount x100` |
| order_no       | string | true  | Merchant order number                        |
| success_url    | string | false | Redirect URL after successful payment                   |
| fail_url       | string | false | Redirect URL after failed payment                   |
| pay_notice_url | string | false | Payment success notification URL                   |
| user_id        | string | false | Merchant user ID                       |
| user_ip        | string | false | Payer IP                       |
|attach|string|false| Additional parameter JSON string for payer information           |
| sign           | string | true  | Signature result, see the signature method at the top of this document               |
|timestamp|string|false| Order timestamp, 10-digit timestamp in seconds              |

- Pay-in `attach` Additional Parameter Field Description

| Name            | Type     | Required    | Description                                                                      |
|---------------|--------|-------|-------------------------------------------------------------------------|
| phone         | string    | false | Phone number (please provide the real phone number whenever possible; use a placeholder if unavailable)                                                     |
| email         | string    | false | Email address (please provide the real email address whenever possible; use a placeholder if unavailable)                                                       |
| product_name  | string    | false | Product name                                                                    |


- Pay-in Order Request Example

```json
{
  "trade_no": 10003,
  "order_no": "p7158412025RAprmNz7lR",
  "app_id": 10002,
  "pay_code": 0,
  "price": 10099,
  "pay_notice_url": "http://host/api/v1/mer/cbtest",
  "attach": "{\"phone\":\"2125550154\",\"email\":\"john.doe@example.com\",\"product_name\":\"Test Product\"}",
  "sign": "3d6dea05a7c08564911b9922e16455c2",
  "user_ip": "198.51.100.15",
  "success_url": "",
  "fail_url": "",
  "user_id": "2677343"
}
```

## 4.2 Pay-in Order Response

| Name         | Type   | Required | Description                                                                                                                                                                                              |
|------------|------|----|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| code         | int    | true | `200`: Order created successfully; others: order creation failed                                                                                                                                                                                |
| msg          | string | true | Failure reason                                                                                                                                                                                            |
| pay_url      | string | false | Payment link                                                                                                                                                                                            |
| qr_code      | string | false | QR code string                                                                                                                                                                                      |
| order_no     | string | true | Merchant order number                                                                                                                                                                                           |
| dis_order_no | string | true | Platform order number                                                                                                                                                                                           |
| create_time <span style="color:red;">Signed even when zero</span>  | int    | true | Creation time                                                                                                                                                                                            |
| pay_info  | string    | false | Payment information JSON string, for example: collection/payment raw information, card number, name, bank, etc. `{"pay_raw":"raw payment info","redirect_url":"payment redirect link"}` |
| sign         | string | true | Signature result, see the signature method at the top of this document                                                                                                                                                                                  |

- Pay-in Order Response Example

Failed:

```json
{
  "code": 1005,
  "msg": "Merchant not found",
  "sign": ""
}
```

Successful:

```json
{
  "code": 200,
  "msg": "",
  "sign": "b449b4b6907204a683ec6c50bff92b01",
  "order_no": "p7158412025J2dZjXLmz0",
  "dis_order_no": "2025071130770572062498816usa1oushe",
  "create_time": 1752825512,
  "pay_url": "https://{api_domain}/checkout/scanqr/943543da169d4757a40bfa49b3eb83b5"
}
```

# 5. Pay-in Callback Notification `post/json`

Push URL: the `pay_notice_url` submitted by the merchant when creating the order. Callback IP: `call_back_server_ip`. Please add our IP to your callback whitelist.

## 5.1 Pay-in Callback Request Parameters

| Name         | Type   | Required  | Description                                                                                                                                                                                       |
|------------|------|-----|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| trade_no <span style="color:red;">Signed even when zero</span>     | int    | true  | Merchant number                                                                                                                                                                                      |
| status       | int    | true  | Order status, <span style="color:red;">`2`: success</span>, `3`: failure                                                                                                                                                                         |
| order_no     | string | true  | Merchant order number                                                                                                                                                                                    |
| dis_order_no | string | true  | Platform order number                                                                                                                                                                                    |
| order_price  | int    | true  | Order amount, unit: USDT (USDT), actual transmitted value is `USDT amount x100`                                                                                                                                                               |
| <span style="color:red;">real_price</span> <span style="color:red;">Signed even when zero</span>   | int    | true  | <span style="color:red;">Actual amount paid by the user, unit: USDT (USDT), actual transmitted value is `USDT amount x100`</span>                                                                                                                                                               |
| nti_time <span style="color:red;">Signed even when zero</span>     | int    | false | Notification initiation time                                                                                                                                                                                   |
| payer        | string | false | JSON string containing payer information `{"account":"account"}`. In addition to the example fields, this parameter currently merges payer-related fields passed by the merchant in `attach`. |
| pay_info  | string    | false | Payment information JSON string, for example: collection/payment raw information, card number, name, bank, etc. 25-10-28                                                                                                                                             |
| create_time <span style="color:red;">Signed even when zero</span>  | int    | true  | Creation time                                                                                                                                                                                     |
| sign         | string | true  | Signature result, see the signature method at the top of this document                                                                                                                                                                           |

- Pay-in Callback Request Example

```json
{
  "trade_no": 10238,
  "status": 2,
  "order_no": "RCG0126042435820040804784",
  "dis_order_no": "Meg1352644s0800usanVMR",
  "order_price": 10000,
  "real_price": 10000,
  "nti_time": 1776680622,
  "payer": "{\"account_no\":\"1234567890\"}",
  "create_time": 1776680593,
  "sign": "7b23565a3dc790b6e55f29f0f0cf5f1a"
}
```
## 5.2 Pay-in Callback Response Description
After successfully processing the callback, please return <span style="color:red;">`success`</span>. The system will then stop pushing this order notification; otherwise, it will continue to retry.

# 6. Pay-out Order API

(The order IP must be whitelisted by contacting us.)
Order URL: `https://{api_domain}/api/v1/payApi/CreatePayOutOrder`

## 6.1 Pay-out Request Parameters

<span style="color:red;">A pay-out request is considered successful unless an explicit failure is returned, even if it times out. Do not submit the request again unless an explicit failure is returned.</span>

| Name             | Type     | Required    | Description                                                                     |
|----------------|--------|-------|------------------------------------------------------------------------|
| trade_no       | int    | true  | Merchant number                                                                    |
| order_no       | string | true  | Merchant order number                                                                  |
| app_id         | int    | true  | Merchant appId                                                               |
| pay_code <span style="color:red;">Signed even when zero</span>       | int    | true  | Product code, contact our operations team to obtain. If omitted or zero, include `pay_code=0` when signing. |
| price          | int    | true  | Order amount, unit: USDT (USDT), integer, actual transmitted value is `USDT amount x100`                                 |
| account_no     | string | true  | Receiving account                                                                   |
| account_type   | string | false | Account type                                   |
| account_name   | string | true  | Name                                                                     |
| bank_code      | string | true  | Bank code                                                                   |
| identify_type  | string | false | ID type  |
| identify_num   | string | false | ID number                                                                   |
| pay_notice_url | string | false | Pay-out success notification URL                                                             |
| attach         | string | false | Additional parameter JSON string                                                           |
| user_ip        | string | false | Beneficiary IP                                                                |
| sign           | string | true  | Signature result, see the signature method at the top of this document                                                         |
| timestamp      | string | false | Order timestamp, 10-digit timestamp in seconds                                                       |

- Pay-out `attach` Additional Parameter Field Description

| Name    | Type     | Required   | Description  |
|-------|--------|------|-----|
| phone |string| false | Phone number |



- Pay-out Request Example

```json
{
  "trade_no": 10003,
  "order_no": "p7158412025MsJydJqT7b",
  "app_id": 10002,
  "pay_code": 1,
  "price": 10001,
  "pay_notice_url": "http://host/api/v1/mer/cbtest",
  "attach": "{\"phone\":\"138000000000\"}",
  "sign": "12f74d71fa929087af79b5083567c453",
  "user_ip": "198.51.100.15",
  "account_type": "CHECKING",
  "account_no": "1234567890",
  "account_name": "John Doe",
  "bank_code": "USDT-OUT",
  "identify_type": "SSN",
  "identify_num": "123-45-6789"
}
```

## 6.2 Pay-out Order Response

| Name         | Type   | Required | Description                                          |
|------------|------|----|---------------------------------------------|
| code         | int    | true | `200`: Order created successfully; others: order creation failed                            |
| msg          | string | true | Failure reason                                        |
| dis_order_no | string | true | Platform order number                                       |
| order_no     | string | true | Merchant order number                                       |
| status       | int    | true | Order status: `2` pay-out success, `3` pay-out failure, `7` rejected, `9` reversed, `10` processing |
| create_time <span style="color:red;">Signed even when zero</span>  | int    | true | Creation time                                        |
| sign         | string | true | Signature result, see the signature method at the top of this document                              |

- Pay-out Order Response Example

Failed:

```json
{
  "code": 1005,
  "msg": "Merchant not found",
  "sign": ""
}
```

Successful:

```json
{
  "code": 200,
  "msg": "",
  "sign": "d3ec1fa0f45bc44218d5fb63bb1beb61",
  "order_no": "p7158412025MsJydJqT7b",
  "dis_order_no": "2025071130776296733810688usa1Dhr7H",
  "create_time": 1752826877,
  "status": 10
}
```

## 6.3 Pay-out Reverse Query Protocol (Optional)

Reverse query support is optional. Merchants choosing to support it must implement an order query endpoint according to this protocol for the platform API to call.

### 6.3.1 Request and Response

The platform API sends JSON using `POST`. The merchant must return HTTP 200 with a flat JSON object. The merchant must verify the request signature and timestamp before querying its own order database. This endpoint is read-only: it must not create orders or initiate payouts, and the same order may be queried multiple times. Each response must echo the nonce from the current request and be signed again.

The request does not include the expected amount. The fields for each direction are listed below; every field listed for that direction is required.

| Field | Type | Request | Response |
| --- | --- | --- | --- |
| `trade_no` | int64 | Merchant ID | Return unchanged |
| `app_id` | int64 | Merchant App ID | Return unchanged |
| `order_no` | string | Merchant order number `MerOrderNo` | The order number found; if the order does not exist, return the queried order number |
| `timestamp` | string | Unix timestamp in seconds; the merchant must verify that the time difference does not exceed 300 seconds | Not included |
| `nonce` | string | 16 cryptographically secure random bytes encoded as 32 lowercase hexadecimal characters | Return unchanged |
| `price` | int64 | Not included | The original order amount recorded by the merchant, in hundredths of the major currency unit (cents, i.e. the amount in major currency units × 100); `0` if the order does not exist |
| `status` | string | Not included | `EXISTS` means the order exists; `NOT_FOUND` means it does not exist. This is independent of payment status |
| `sign` | string | Request signature | A new signature calculated over the response fields |

The following examples use the public test key `demo_merchant_key`. The fixed timestamp and nonce are only for demonstrating signature verification; live requests must use a current timestamp and a fresh, cryptographically secure random nonce.

Request:

```json
{
  "trade_no": 10001,
  "app_id": 10002,
  "order_no": "M202611050001",
  "timestamp": "1793836800",
  "nonce": "00112233445566778899aabbccddeeff",
  "sign": "9c87ab59f72fc33050c687b19d0f49d6"
}
```

Response:

```json
{
  "trade_no": 10001,
  "app_id": 10002,
  "order_no": "M202611050001",
  "price": 10000,
  "status": "EXISTS",
  "nonce": "00112233445566778899aabbccddeeff",
  "sign": "8e045eddca1f5c2d22480ceb5681c4ae"
}
```

### 6.3.2 Signing and Validation

The signing and validation rules in this section apply to this reverse query endpoint. Exclude `sign` when signing; all other protocol fields must participate, including `price=0`. Convert numeric values to decimal integers and preserve string values unchanged. Sort by field name in ascending order and concatenate as `key=value&key=value` without URL encoding, then append `&key=MERCHANT_SECRET_KEY`. Calculate MD5 over the UTF-8 bytes of the resulting string and output 32 lowercase hexadecimal characters.

The platform API recalculates the signature using the response fields and uses a constant-time comparison. Compare the recalculated result with the signature in the response, not with the original order signature or the signature of the current request. The signing method must not output the signing string containing the secret key.

The platform API validates the structure, signature, and business fields in that order. It continues with prechecks only after all validations pass:

- Reject JSON with missing fields, `null` values, duplicate keys, unknown fields, multiple top-level values, or incorrect types. Numeric values must be within the int64 range. `price` accepts only a JSON integer, not a string, a decimal, or exponent notation.
- The merchant ID, App ID, and nonce in the response must match the current request. The merchant order number must match exactly, and the existence status must be `status=EXISTS`.
- The amount must match the platform's locally stored original order amount. The platform's local master order `Amount` is in major currency units: multiply it by 100 using decimal arithmetic, verify that the result is a positive integer and does not overflow int64, and only then convert it to int64. Do not truncate floating-point values or compare against the actual paid amount, credited amount, or fees. Even if `price` is read from the original request, the original master order amount must still be checked.

# 7. Pay-out Callback Notification

Push URL: the `pay_notice_url` submitted by the merchant when creating the order. Callback IP: `call_back_server_ip`. Please add our IP to your callback whitelist.

## 7.1 Pay-out Callback Request Parameters

| Name         | Type   | Required  | Description                                            |
|------------|------|-----|-----------------------------------------------|
| trade_no <span style="color:red;">Signed even when zero</span>     | int    | true  | Merchant number                                           |
| order_no     | string | true  | Merchant order number                                         |
| dis_order_no | string | true  | Platform order number                                         |
| order_price        | int    | true  | Order amount, unit: USDT (USDT), actual transmitted value is `USDT amount x100`                                     |
| fee          | int    | false | Order fee, unit: USDT (USDT), actual transmitted value is `USDT amount x100`                         |
| <span style="color:red;">real_price</span> <span style="color:red;">Signed even when zero</span>   | int    | false | <span style="color:red;">Actual payout amount</span>. Contact support to enable `disburse_real_price=1`. When enabled, the callback sends and signs `real_price=0` if the payout has not succeeded. When disabled, the callback omits the field. |
| status       | int    | true  | Order status, <span style="color:red;">`2` pay-out success</span>, `3` pay-out failure, `7` rejected, `9` reversed               |
| pay_info  | string    | false | Payment information JSON string, for example: collection/payment raw information, card number, name, bank, `utr2`, etc. |
| remark       | string | false | Failure reason                                          |
| create_time <span style="color:red;">Signed even when zero</span>  | int    | true  | Creation time                                          |
| sign         | string | true  | Signature result, see the signature method at the top of this document                                |
| nti_time <span style="color:red;">Signed even when zero</span>     | int    | true | Notification initiation time                                        |

- Pay-out Callback Request Example

```json
{
  "trade_no": 10000,
  "status": 2,
  "order_no": "20060354339090013",
  "dis_order_no": "Meg2352644o2nmjo0800usaYZ2A",
  "order_price": 11000,
  "nti_time": 1776665229,
  "create_time": 1776665034,
  "sign": "d2f74c18dca3bd6bd79172a1a7c26d9a",
  "pay_info": "{\"utr2\":\"611011445289\"}"
}
```
## 7.2 Pay-out Callback Response Description
After successfully processing the callback, please return <span style="color:red;">`success`</span>. The system will then stop pushing this order notification; otherwise, it will continue to retry.

# 8. Order Query API (Shared by Pay-in and Pay-out)

(The requesting IP must be whitelisted by contacting us.)
Query URL: `https://{api_domain}/api/v1/payApi/QueryOrder`

## 8.1 Query Request Parameters

| Name         | Type   | Required | Description                        |
|------------|------|----|---------------------------|
| order_type | string | true | `pay_out`: pay-out, `pay_in`: pay-in    |
| trade_no   | int    | true | Merchant number                      |
| app_id         | int    | true  | Merchant appId                    |
| dis_order_no | string | false | Platform order number                |
| order_no | string | false  | Merchant order number                |
| sign       | string | true | Signature result, see the signature method at the top of this document |

- Query Request Example

```json
{
  "order_type": "pay_in",
  "trade_no": 165,
  "app_id": 165,
  "dis_order_no": "p7158277185f96603047656571",
  "sign": "db3406277185f9660b3b928d6adc7bc4"
}
```

## 8.2 Query Response

| Name         | Type   | Required  | Description                                                                                                                                                |
|------------|------|-----|---------------------------------------------------------------------------------------------------------------------------------------------------|
| code         | int    | true  | `200`: Query successful; others: failed                                                                                                                                    |
| msg          | string | true  | Reason for query failure                                                                                                                                            |
| trade_no <span style="color:red;">Signed even when zero</span>     | int    | true  | Merchant number                                                                                                                                               |
| <span style="color:red;">real_price</span>   | int    | true  | <span style="color:red;">Actual paid amount, unit: USDT (USDT), actual transmitted value is `USDT amount x100`</span>                                                                                                                              |
| status       | int    | true  | Order status: `1` unpaid, <span style="color:red;">`2` success</span>, `3` failure, `7` rejected, `9` reversed, `10` processing                                                                                                       |
| success_time <span style="color:red;">Signed even when zero</span> | int    | true  | Success timestamp. If the order has not succeeded or has no recorded completion time, the signed value is `0`. |
| order_no     | string | true  | Merchant order number                                                                                                                                             |
| dis_order_no | string | true  | Platform order number                                                                                                                                             |
| remark       | string | true  | Pay-out failure reason                                                                                                                                            |
| fee          | int    | false | Order fee, unit: USDT (USDT), actual transmitted value is `USDT amount x100`                                                                                                                               |
| create_time <span style="color:red;">Signed even when zero</span>  | int    | true  | Creation time                                                                                                                                              |
| payer        | string | false | JSON string containing payer information `{"account_name":"name","account_type":"account type","account_no":"account","identify_type":"ID type","identify_num":"ID number"}` |
| pay_info  | string    | false | Payment information JSON string, for example: collection/payment raw information, card number, name, bank, etc. 25-10-28 |
| sign         | string | true  | Signature result, see the signature method at the top of this document                                                                                                                                    |
|utr2|string|false|Bank order number|

- Query Response Example

Failed:

```json
{
  "code": 1017,
  "msg": "Order record does not exist"
}
```

Successful:

```json
{
  "code": 200,
  "msg": "success",
  "trade_no": 123,
  "real_price": 10000,
  "status": 2,
  "success_time": 1693057443,
  "order_no": "47210116924681604173",
  "dis_order_no": "lufei169246816001692",
  "remark": "",
  "fee": 10,
  "create_time": 1695317066,
  "payer": "{\"name\":\"John Doe\",\"email\":\"john.doe@gmail.com\",\"phone\":\"2125550154\",\"identify_type\":\"SSN\",\"identify_num\":\"123-45-6789\"}",
  "sign": "db3406277185f9660b3b928d6adc7bc4"
}
```

# 9. Pay-out Balance Query API

(The requesting IP must be whitelisted by contacting us.)
URL: `https://{api_domain}/api/v1/payApi/QueryBalance`

## 9.1 Balance Request Parameters

| Name     | Type   | Required | Description             |
|--------|------|----|----------------|
| trade_no | int    | true | Merchant number            |
| app_id   | int    | true | Merchant appid       |
| sign     | string | true | Signature result, see the signature method at the top of this document |

- Balance Request Example

```json
{
  "trade_no": 165,
  "app_id": 281,
  "sign": "db3406277185f9660b3b928d6adc115"
}
```

## 9.2 Balance Response

| Name    | Type   | Required | Description                        |
|-------|------|----|---------------------------|
| code    | int    | true | `200`: Query successful; others: failed      |
| msg     | string | true | Failure reason                    |
| balance | int    | true | Balance, unit: USDT (USDT), actual transmitted value is `USDT amount x100`       |
| balance_frozen | int    | false | Frozen balance, unit: USDT (USDT), actual transmitted value is `USDT amount x100` |
| sign    | string | true | Signature result, see the signature method at the top of this document |

- Balance Response Example

Failed:

```json
{
  "code": 10001,
  "msg": "Merchant does not exist"
}
```

Successful:

```json
{
  "code": 200,
  "msg": "success",
  "balance": 10000,
  "balance_frozen": 1000,
  "sign": "db3406277185f9660b3b928d6adc7bc4"
}
```
# 10. Payment Voucher Query API

(The requesting IP must be whitelisted by contacting us.)
URL: `https://{api_domain}/api/v1/payApi/QueryCertificate`

## 10.1 Payment Voucher Request Parameters

| Name     | Type   | Required | Description             |
|--------|------|----|----------------|
| trade_no | int    | true | Merchant number            |
| app_id   | int    | true | Merchant appid       |
| order_no   | string    | false | Merchant order number, choose one of `order_no` or `dis_order_no`    |
| dis_order_no   | string    | false | Platform order number, choose one of `order_no` or `dis_order_no`    |
| sign     | string | true | Signature result, see the signature method at the top of this document |

- Payment Voucher Request Example

```json
{
  "trade_no": 10003,
  "app_id": 10003,
  "order_no": "",
  "dis_order_no": "35011C02gljuf6k0800usa1lVY",
  "sign": "3969f17cd1a551769f85967d0a05b7b6"
}
```

## 10.2 Payment Voucher Response Parameters

| Name    | Type   | Required | Description                        |
|-------|------|----|---------------------------|
| code    | int    | true | `200`: Response successful; others: failed      |
| msg     | string | true | Failure reason                    |
| img_link | string    | false | Voucher link       |
| img_base | string    | false | Base64 content of the generated voucher                 |
| sign    | string | true | Signature result, see the signature method at the top of this document |

- Payment Voucher Response Example
  No payment voucher available
```json
{
  "code":200,
  "msg":"No payment voucher available at the moment",
  "sign": "",
  "img_link": "",
  "img_base": ""
}
```
Payment voucher available
```json
{
  "code": 200,
  "msg": "",
  "sign": "3969f17cd1a551769f85967d0a05b7b6",
  "img_link": "http://dsggfgdsf.djdj?ddd=snn",
  "img_base": "data:image/png;base64,hfhshdhfhfh"
}
```

# 11. Error Codes

| Status Code  | Description                |
|------|-------------------|
| 200  | Success                |
| 1000 | Internal error              |
| 1001 | IP is not in the merchant IP whitelist       |
| 1002 | Parameter error              |
| 1003 | Signature error              |
| 1004 | This API is not enabled for the current merchant (contact operations to verify: merchant or App does not exist / is disabled / payment product is not configured)   |
| 1005 | Merchant does not exist             |
| 1006 | Current user IP is blacklisted       |
| 1007 | Current user is blacklisted         |
| 1008 | Merchant App does not exist          |
| 1009 | Payment product does not exist           |
| 1010 | Payment channel does not exist           |
| 1011 | Payment channel development is not completed yet and is temporarily unavailable  |
| 1012 | Payment channel exception, please try again later      |
| 1013 | The current order volume is too high, please try again later      |
| 1014 | Duplicate order number             |
| 1015 | Insufficient app balance           |
| 1016 | The same user is placing orders too frequently, please try again later    |
| 1017 | Order record does not exist           |
| 1018 | Current amount is not supported           |
| 1019 | Payment collection is not enabled in the current app's country |
| 1020 | Pay-out is not enabled in the current app's country |
| 1021 | Failure                |
|1036|API not open|
|1037|Currency not supported|
|1038|Abnormal UTR returned in pay-in callback|
| 9999 | Other error              |
|3000|System under upgrade and maintenance, order placement is temporarily suspended, please try again later|

# 12. Pay-in Payment Method `pay_method`

| Field Name      |  Value    | Description      |
|-----------|-------|---------|
| pay_method         | USDT-IN    | USDT pay-in |


# 13. Pay-out Bank Code `bank_code`

| Field Name      | Code         | Description      |
|:----------|:-----------|:--------|
| bank_code | USDT-OUT    | USDT pay-out |



# 14. Document Update Time
```
2026-12-10 17:29:57
```
