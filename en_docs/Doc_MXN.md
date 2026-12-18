# 1. Integration Process

> 1. Business negotiation for account opening and communication regarding relevant rates.
> 
> 2. Contact operations to create Merchant ID, Secret Key, Merchant AppId, Product Code, and apiUrl.
> 
> 3. Upon completion of development, both parties conduct joint debugging and testing to verify the integrity of requests, reporting, and other information.

# 2. Md5 Signature Algorithm

> 1. Exclude the `sign` field and parameters whose value is `null` or the empty string `""`. For `QueryOrder` responses, include `otherOrder` as compact JSON only when the array is nonempty (see section 8.2). Sort the remaining parameters by name in ascending order. For the fields listed below, include numeric zero as `field=0` in the signing string.
> 
> 2. Combine them in the format key1=value1&key2=value2.
> 
> 3. Append the merchant secret key: key1=value1&key2=value2...&key=MerchantSecretKey.
> 
> 4. sign=md5(the string assembled in the previous step). The signature result is a 32-bit lowercase string.
> 
> 5. The signature key can be found in the Merchant Backend -> Basic Information, or by inquiring with our customer service.

| API context | Field | How to sign or verify zero |
| --- | --- | --- |
| Pay-in and payout order requests | `pay_code` | <span style="color:red;">Signed even when zero</span>. If omitted, include `pay_code=0` when signing. |
| Order query response (`QueryOrder`) | `success_time`, `trade_no`, `create_time` | <span style="color:red;">Signed even when zero</span>. |
| Payout callbacks, including retries and resends | `real_price` | <span style="color:red;">Signed even when zero</span>. Skip this field if the callback omits it. |
| Pay-in and payout order responses | `create_time` | <span style="color:red;">Signed even when zero</span>. |
| Pay-in and payout callbacks | `trade_no`, `nti_time`, `create_time` | <span style="color:red;">Signed even when zero</span>. |
| Pay-in callbacks | `real_price` | <span style="color:red;">Signed even when zero</span>. |

# 3. Precautions

## 3.1 Interface Related
> 1. All interfaces in this document use standard HTTP communication protocols, submitted via POST. Both request and response Content-type are application/json, and the character encoding is unified as UTF-8.
> 
> 2. The currency unit is <span style="color:red;"> Centavo </span>.
> 
> 3. The IP address for requesting the interface needs to be whitelisted.
> 
> 4. Collect the real user IP for user_ip as much as possible; if truly unavailable, leave it blank. Do not use local IPs like 127.0.0.1.

## 3.2 Callback Related

> 1. The callback reception was successful. Please return the text "<span style="color:red;">success</span>". This text must not contain any other characters. Otherwise, the system will no longer push this order information; otherwise, it will push it multiple times.
> 
> 2. During asynchronous notification interaction, if the received response is not `success`, it is considered a notification failure, and notifications will be re-initiated periodically based on a certain strategy. The notification intervals are: 1m, 1m, 4m, 10m, 10m, 1h, 2h, 6h, 15h.
> 
> 3. If the pay_notice_url notification address is empty, it will be considered that the merchant does not need a callback, and the system will not push a notification.

# 4. Pay-in (Collection) Order Interface

(The order placement IP needs to be whitelisted by contacting us)
Order address: https://{api_domain}/api/v1/payApi/CreatePayInOrder

## 4.1 Pay-in - Order Request Parameters

| Name      | Type  | Required | Description                                                                                              |
|----------------|--------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| trade_no    | int  | true   | Merchant ID.                                                                                             |
| app_id     | int  | true   | Merchant appId.                                                                                            |
| pay_code <span style="color:red;">Signed even when zero</span>    | int  | true   | Product code, obtained from our operations. If omitted or zero, include `pay_code=0` when signing. |
| pay_method   | string | true   | Payment method, refer to the Payment Method Dictionary.                                                                        |
| price     | int  | true   | Order amount, unit: Centavo, integer. Cannot have decimal points after converting to Peso.                                                       |
| order_no    | string | true   | Merchant order number.                                                                                        |
| success_url  | string | false  | Redirect URL for successful payment.                                                                                 |
| fail_url    | string | false  | Redirect URL for failed payment.                                                                                   |
| pay_notice_url | string | false  | Notification URL for successful payment.                                                                               |
| user_id    | string | true   | System user ID.                                                                                            |
| user_ip    | string | true   | Payer IP address.                                                                                           |
| attach     | string | false   | Additional parameters in JSON string format: {"name":"Name", "phone":"Phone", "email":"Email"} (Recommended).                                             |
| sign      | string | true   | Signature result, see the top of the document for the signature method.                                                                |
| timestamp   | string | false  | Order timestamp (10-digit timestamp in seconds).                                                                           |

- Pay-in - attach additional parameter field description

| Name | Type  | Required | Description  |
|-------|--------|----------|---------------|
| name | string | false  | Payer name.  |
| phone | string | false  | Payer phone. |
| email | string | false  | Payer email. |

- Pay-in - Order Request Example

```json
{
 "trade_no": 10003,
 "order_no": "p7158412025RAprmNz7lR",
 "app_id": 10002,
 "pay_code": 0,
 "price": 10099,
 "pay_notice_url": "http://host/api/v1/mer/cbtest",
 "attach": "",
 "sign": "3d6dea05a7c08564911b9922e16455c2",
 "user_ip": "87.200.59.100",
 "success_url": "",
 "fail_url": "",
 "user_id": "2677343"
}
```

## 4.2 Pay-in - Order Response

| Name     | Type  | Required | Description                                                  |
|--------------|--------|----------|---------------------------------------------------------------------------------------------------------------|
| code     | int  | true   | 200: Success; Others: Failure.                                        |
| msg     | string | true   | Failure reason.                                                |
| pay_url   | string | false  | Payment link.                                                 |
| qr_code   | string | false  | PIX QR code string.                                              |
| order_no   | string | true   | Merchant order number.                                            |
| dis_order_no | string | true   | Platform order number.                                            |
| create_time <span style="color:red;">Signed even when zero</span> | int  | true   | Creation time.                                                |
| pay_info   | string | false  | Payment information JSON string. e.g., {"pay_raw":"Original payment info, merchant can convert to QR code."} |
| sign     | string | true   | Signature result, see the top of the document for the signature method.                    |

- Pay-in - Order Response Example

Failure:

```json
{
 "code": 1005,
 "msg": "Merchant not found",
 "sign": ""
}
```

Success:

```json
{
 "code": 200,
 "msg": "",
 "sign": "b449b4b6907204a683ec6c50bff92b01",
 "order_no": "p7158412025J2dZjXLmz0",
 "dis_order_no": "2025071130770572062498816india1oushe",
 "create_time": 1752825512,
 "pay_url": "https://api.sunpayinr.net/checkout/scanqr/943543da169d4757a40bfa49b3eb83b5"
}
```

# 5. Pay-in Callback Notification (post/json)

Push address: The `pay_notice_url` provided by the merchant during order placement. Callback IP: `call_back_server_ip`. Please add our IP to your callback whitelist.

## 5.1 Pay-in Callback - Request Parameters

| Name     | Type  | Required | Description                                                                                                                              |
|--------------|--------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| trade_no <span style="color:red;">Signed even when zero</span>   | int  | true   | Merchant ID.                                                                                                                             |
| status    | int  | true   | Order status: <span style="color:red;">2. Success</span>, 3. Failure.                                                                                                                 |
| order_no   | string | true   | Merchant order number.                                                                                                                        |
| dis_order_no | string | true   | Platform order number.                                                                                                                        |
| order_price | int  | true   | Order amount, unit: Centavo.                                                                                                                      |
| <span style="color:red;">real_price</span> <span style="color:red;">Signed even when zero</span>  | int  | true   | <span style="color:red;">Actual amount paid by the user, unit: Centavo.</span>                                                                                                             |
| nti_time <span style="color:red;">Signed even when zero</span>   | int  | false  | Notification initiation time.                                                                                                                     |
| payer    | string | false  | JSON string, payer info: {"name":"Name", "account":"Account", "bank":"User Bank Code", "utr2":"Bank serial number", "email":"Email", "phone":"Phone", "identify_type":"Identity Type", "identify_num":"RFC, CURP"}. Also includes payer-related fields from `attach`. |
| pay_info   | string | false  | Payment information JSON string. e.g., original pay-in/pay-out info, card number, name, bank, TIN, etc.                                                                                  |
| create_time <span style="color:red;">Signed even when zero</span> | int  | true   | Creation time.                                                                                                                            |
| sign     | string | true   | Signature result, see the top of the document for the signature method.                                                                                                |

- Pay-in Callback - Request Parameter Example

```json
{
 "trade_no": 10003,
 "status": 3,
 "order_no": "p71584120256SlWlKkymb",
 "dis_order_no": "2025071130460153942908928india1sKQbX",
 "order_price": 10099,
 "real_price": 10000,
 "payer": "{\"name\":\"Juan Perez\",\"email\":\"juan.perez@example.mx\",\"phone\":\"5512345678\",\"identify_type\":\"RFC\",\"identify_num\":\"XAXX010101000\"}",
 "nti_time": 1752826164,
 "create_time": 1752751502,
 "sign": "eba7f27e0f49581d8784294ef29f994d"
}
```

## 5.2 Pay-in Callback - Response Description
If the callback is successfully received and processed, please return <span style="color:red;">`success`</span>. The system will stop pushing this order information; otherwise, it will be resent multiple times.

## 5.3 Repeated QR Code Callback for Pay-in

Applicable scenario:

- The user pays again using a previously generated QR code.
- The merchant does not submit a new pay-in order.
- The merchant may later receive another successful callback for the same merchant order number.

In this scenario, the merchant will receive a new successful pay-in callback.

Callback rules:

- `order_no` remains the original merchant order number.
- `dis_order_no` is the platform order number for this callback.
- `status` reflects the payment result of this callback. For a successful payment, the value is `2`.
- `order_price` is the merchant's original order amount.
- `real_price` is the actual paid amount for this payment.

Merchant handling recommendations:

- Treat `dis_order_no` as the unique platform-side order number.
- If multiple successful callbacks are received for the same `order_no`, use `dis_order_no` for idempotency handling and reconciliation.
- When querying an order, it is recommended to use `dis_order_no` first.

Example:

```text
First order:
  Merchant order number order_no     = M001
  Platform order number dis_order_no = SN20260607000001

When another successful callback is received later:
  Merchant order number order_no     = M001
  New platform order number dis_order_no = SN20260607000002
```

Repeated QR code successful callback example:

```json
{
 "trade_no": 10003,
 "status": 2,
 "order_no": "M001",
 "dis_order_no": "SN20260607000002",
 "order_price": 10099,
 "real_price": 10099,
 "payer": "{\"name\":\"Name\",\"account\":\"Account\",\"bank\":\"Bank Code\",\"utr2\":\"Bank Serial Number\"}",
 "nti_time": 1752826164,
 "create_time": 1752751502,
 "sign": "eba7f27e0f49581d8784294ef29f994d"
}
```

# 6. Pay-out (Disbursement) Order Interface

(The order placement IP needs to be whitelisted by contacting us)
Order address: https://{api_domain}/api/v1/payApi/CreatePayOutOrder

## 6.1 Pay-out - Request Parameters

<span style="color:red;">A pay-out request is considered successful unless an explicit failure is returned, even if it times out. Do not submit the request again unless an explicit failure is returned.</span>

| Name      | Type  | Required | Description                                     |
|----------------|--------|----------|-------------------------------------------------------------------------------------|
| trade_no    | int  | true   | Merchant ID.                                    |
| order_no    | string | true   | Merchant order number.                               |
| app_id     | int  | true   | Merchant appId.                                   |
| pay_code <span style="color:red;">Signed even when zero</span>    | int  | true   | Product code, obtained from our operations. If omitted or zero, include `pay_code=0` when signing. |
| price     | int  | true   | Order amount, unit: Centavo, integer.                         |
| account_no   | string | true   | Receiving account number.                              |
| account_type  | string | true   | Account type: CLABE, BANK.                             |
| account_name  | string | true   | Name.                                        |
| bank_code   | string | true   | Receiving bank code, refer to bank codes.                      |
| identify_type | string | false   | Identity type: Mexico (RFC, CURP).                         |
| identify_num  | string | false   | Identity number.                                  |
| pay_notice_url | string | false  | Notification URL for successful pay-out.                      |
| attach     | string | true   | Additional parameters: {"email":"Email", "phone":"Phone", "bank_name":"Bank Name"}. |
| user_ip    | string | true   | Receiving user IP address.                             |
| sign      | string | true   | Signature result, see the top of the document for the signature method.       |
| timestamp   | string | false  | Order timestamp (10-digit timestamp in seconds).                  |

- Pay-out - Request Parameter Example

```json
{
 "trade_no": 10003,
 "order_no": "p7158412025MsJydJqT7b",
 "app_id": 10002,
 "pay_code": 1,
 "price": 10001,
 "pay_notice_url": "http://host/api/v1/mer/cbtest",
 "attach": "{\"email\":\"Email\",\"phone\":\"Phone\",\"bank_name\":\"Bank Name\"}",
 "sign": "12f74d71fa929087af79b5083567c453",
 "user_ip": "87.200.59.100",
 "account_type": "CLABE",
 "account_no": "032180000118359719",
 "account_name": "Juan Perez",
 "bank_code": "BANAMEX",
 "identify_type": "RFC",
 "identify_num": "XAXX010101000"
}
```

## 6.2 Pay-out - Order Response

| Name     | Type  | Required | Description                                  |
|--------------|--------|----------|-------------------------------------------------------------------------------|
| code     | int  | true   | 200: Success; Others: Failure.                        |
| msg     | string | true   | Failure reason.                                |
| dis_order_no | string | true   | Platform order number.                            |
| order_no   | string | true   | Merchant order number.                            |
| status    | int  | true   | Order status: 2. Success, 3. Failure, 7. Rejected, 9. Reversal, 10. Processing. |
| create_time <span style="color:red;">Signed even when zero</span> | int  | true   | Creation time.                                |
| sign     | string | true   | Signature result, see the top of the document for the signature method.    |

- Pay-out - Order Response Example

Failure:

```json
{
 "code": 1005,
 "msg": "Merchant not found",
 "sign": ""
}
```

Success:

```json
{
 "code": 200,
 "msg": "",
 "sign": "d3ec1fa0f45bc44218d5fb63bb1beb61",
 "order_no": "p7158412025MsJydJqT7b",
 "dis_order_no": "2025071130776296733810688india1Dhr7H",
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

Push address: The `pay_notice_url` provided by the merchant during order placement. Callback IP: `call_back_server_ip`. Please add our IP to your callback whitelist.

## 7.1 Pay-out Callback Request Parameters

| Name     | Type  | Required | Description                                |
|--------------|--------|----------|---------------------------------------------------------------------------|
| trade_no <span style="color:red;">Signed even when zero</span>   | int  | true   | Merchant ID.                               |
| order_no   | string | true   | Merchant order number.                          |
| dis_order_no | string | true   | Platform order number.                          |
| order_price | int  | true   | Order amount, unit: Centavo.                        |
| fee     | int  | false  | Order fee, unit: Centavo.                          |
| <span style="color:red;">real_price</span> <span style="color:red;">Signed even when zero</span>   | int    | false | <span style="color:red;">Actual payout amount</span>. Contact support to enable `disburse_real_price=1`. When enabled, the callback sends and signs `real_price=0` if the payout has not succeeded. When disabled, the callback omits the field. |
| status    | int  | true   | Order status: <span style="color:red;">2. Success</span>, 3. Failure, 7. Rejected, 9. Reversal.      |
| pay_info   | string | false  | Payment information.                           |
| remark    | string | false  | Failure reason.                              |
| create_time <span style="color:red;">Signed even when zero</span> | int  | true   | Creation time.                              |
| sign     | string | true   | Signature result, see the top of the document for the signature method.  |
| nti_time <span style="color:red;">Signed even when zero</span>   | int  | true   | Notification initiation time.                       |

- Pay-out Callback Request Example

```json
{
 "trade_no": 10000,
 "status": 2,
 "order_no": "20060354339090013",
 "dis_order_no": "Meg2352644o2nmjo0800indiaYZ2A",
 "order_price": 11000,
  "nti_time": 1776665229,
 "create_time": 1776665034,
 "sign": "d2f74c18dca3bd6bd79172a1a7c26d9a",
 "pay_info": ""
}
```

## 7.2 Pay-out Callback Response Description
If the callback is successfully received and processed, please return <span style="color:red;">`success`</span>. The system will stop pushing this order information; otherwise, it will be resent multiple times.

# 8. Query Order Interface (Common for Pay-in and Pay-out)

(The (Request IP needs to be whitelisted by contacting us)
Query address: https://{api_domain}/api/v1/payApi/QueryOrder

## 8.1 Query Request Parameters

| Name     | Type  | Required | Description                               |
|--------------|--------|----------|-------------------------------------------------------------------------|
| order_type  | string | true   | pay_out: Disbursement, pay_in: Collection.               |
| trade_no   | int  | true   | Merchant ID.                              |
| app_id    | int  | true   | Merchant appId.                             |
| dis_order_no | string | false   | Platform order number.                         |
| order_no | string | false  | Merchant  order number.              |
| sign     | string | true   | Signature result, see the top of the document for the signature method. |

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

| Name     | Type  | Required | Description                                                                                                 |
|--------------|--------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| code     | int  | true   | 200: Query successful; Others: Failure.                                                                                   |
| msg     | string | true   | Query failure reason.                                                                                            |
| trade_no <span style="color:red;">Signed even when zero</span>   | int  | true   | Merchant ID.                                                                                                 |
| <span style="color:red;">real_price</span>  | int  | true   | <span style="color:red;">Actual amount paid, unit: Centavo.</span>                                                                                       |
| status    | int  | true   | Order status: 1. Unpaid, <span style="color:red;">2. Success</span>, 3. Failure, 7. Rejected, 9. Reversal, 10. Processing.                                                          |
| success_time <span style="color:red;">Signed even when zero</span> | int  | true   | Success timestamp. If the order has not succeeded or has no recorded completion time, the signed value is `0`. |
| order_no   | string | true   | Merchant order number.                                                                                            |
| dis_order_no | string | true   | Platform order number.                                                                                            |
| otherOrder   | []string | true  | Other platform order numbers for repeat payments on the same pay-in order. The array excludes amounts, statuses, and transaction references. **Signed only when nonempty.** |
| remark    | string | true   | Reason for pay-out failure.                                                                                         |
| fee     | int  | false  | Order fee, unit: Centavo.                                                                                           |
| create_time <span style="color:red;">Signed even when zero</span> | int  | true   | Creation time.                                                                                                |
| payer    | string | false  | JSON string, payer info: {"account_name":"Name", "account_type":"Account Type: CLABE, BANK", "account_no":"Account", "identify_type":"Identity Type", "identify_num":"RFC, CURP"}.       |
| pay_info   | string | false  | Payment information JSON string. e.g., original pay-in/pay-out info, card number, name, bank, etc.                                                      |
| sign     | string | true   | Signature result, see the top of the document for the signature method.                                                                   |
| utr2     | string | false  | Bank order number.                                                                                              |

- Query Response Example

Failure:

```json
{
 "code": 1017,
 "msg": "Order record does not exist"
}
```

Success:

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
 "otherOrder": [],
 "remark": "",
 "fee": 10,
 "create_time": 1695317066,
 "payer": "{\"account_name\":\"Juan Perez\",\"account_type\":\"CLABE\",\"account_no\":\"032180000118359719\",\"identify_type\":\"RFC\",\"identify_num\":\"XAXX010101000\"}",
 "sign": "db3406277185f9660b3b928d6adc7bc4"
}
```

**Multiple payments for one pay-in order (`otherOrder`)**

- Callbacks for repeat payments using the same QR code are currently available only in Mexico. Only `QueryOrder` returns `otherOrder`. Asynchronous pay-in callbacks omit this field.
- To look up related orders, query by merchant order number (`order_no`) and omit `dis_order_no`. If there are no duplicate payments, `otherOrder` is usually `[]` but may be `null` in cached responses.
- If you supply a platform order number (`dis_order_no`), the platform skips the lookup for related orders and returns `[]` in `otherOrder`.

For example, a customer pays for order `MER001` three times. A query by `order_no` returns `PAY001` in `dis_order_no` and the remaining two platform order numbers in `otherOrder`.

```json
{
  "order_no": "MER001",
  "dis_order_no": "PAY001",
  "otherOrder": ["PAY002", "PAY003"]
}
```

**Verifying signatures with `otherOrder`**

- Omit the entire field if its value is `[]` or `null`.
- For a nonempty array, preserve the order of the elements and serialize the array as compact JSON without spaces after commas. In this example, include `otherOrder=["PAY002","PAY003"]` as a single parameter and sort it with the other parameters by field name in ascending order.

# 9. Pay-out Balance Query Interface

(The (Request IP needs to be whitelisted by contacting us)
Address: https://{api_domain}/api/v1/payApi/QueryBalance

## 9.1 Balance Request Parameters

| Name   | Type  | Required | Description                               |
|----------|--------|----------|-------------------------------------------------------------------------|
| trade_no | int  | true   | Merchant ID.                              |
| app_id  | int  | true   | Merchant appid.                             |
| sign   | string | true   | Signature result, see the top of the document for the signature method. |

- Balance Request Example

```json
{
 "trade_no": 165,
 "app_id": 281,
 "sign": "db3406277185f9660b3b928d6adc115"
}
```

## 9.2 Balance Response

| Name      | Type  | Required | Description                               |
|----------------|--------|----------|-------------------------------------------------------------------------|
| code      | int  | true   | 200: Query successful; Others: Failure.                 |
| msg      | string | true   | Failure reason.                             |
| balance    | int  | true   | Balance, unit: Centavo.                          |
| balance_frozen | int  | false  | Frozen balance, unit: Centavo.                      |
| sign      | string | true   | Signature result, see the top of the document for the signature method. |

- Balance Response Example

Failure:

```json
{
 "code": 10001,
 "msg": "Merchant does not exist"
}
```

Success:

```json
{
 "code": 200,
 "msg": "success",
 "balance": 10000,
 "balance_frozen": 1000,
 "sign": "db3406277185f9660b3b928d6adc7bc4"
}
```
# 10. Payment Voucher Query Interface

(The (Request IP needs to be whitelisted by contacting us)
Address: https://{api_domain}/api/v1/payApi/QueryCertificate

## 10.1 Payment Voucher Request Parameters

| Name     | Type  | Required | Description                                |
|--------------|--------|----------|---------------------------------------------------------------------------|
| trade_no   | int  | true   | Merchant ID.                               |
| app_id    | int  | true   | Merchant appid.                              |
| order_no   | string | false  | Merchant order number (choose either this or dis_order_no).        |
| dis_order_no | string | false  | Platform order number (choose either this or order_no).          |
| sign     | string | true   | Signature result, see the top of the document for the signature method. |

- Payment Voucher Request Example

```json
{
  "trade_no": 10003,
  "app_id": 10003,
  "order_no": "",
  "dis_order_no": "35011C02gljuf6k0800india1lVY",
  "sign": "3969f17cd1a551769f85967d0a05b7b6"
}
```

## 10.2 Payment Voucher Response Parameters

| Name   | Type  | Required | Description                               |
|----------|--------|----------|-------------------------------------------------------------------------|
| code   | int  | true   | 200: Response successful; Others: Failure.               |
| msg   | string | true   | Failure reason.                             |
| img_link | string | false  | Voucher link.                              |
| img_base | string | false  | Base64 code generated for the voucher.                 |
| sign   | string | true   | Signature result, see the top of the document for the signature method. |

- Payment Voucher Response Example
 No payment voucher:
```json
{
"code":200,
"msg":"No payment voucher available at the moment",
"sign": "",
"img_link": "",
"img_base": ""
}
```
 With payment voucher:
```json
{
"code": 200,
"msg": "",
"sign": "3969f17cd1a551769f85967d0a05b7b6",
"img_link": "http://dsggfgdsf.djdj?ddd=snn",
"img_base": "data:image/png;base64,hfhshdhfhfh"
}
```

# 11. Payment Method (Pay-in Field: pay_method)

| Field   | Country | Value | Description  |
|------------|----------|-------|--------------|
| pay_method | Mexico  | CLABE | Mexico CLABE |
| pay_method | Mexico  | OXXO  | Mexico OXXO  |




# 12. Bank Code

| Field Name | Code            | Bank Name |
|:-----------|:----------------|:---------|
| bank_code  | CB_INTERCAM     | CB INTERCAM |
| bank_code  | MULTIVA_BANCO   | MULTIVA BANCO |
| bank_code  | LIBERTAD        | LIBERTAD |
| bank_code  | ARCUS           | ARCUS |
| bank_code  | NAFIN           | NAFIN |
| bank_code  | MASARI          | MASARI |
| bank_code  | CI_BOLSA        | CI BOLSA |
| bank_code  | BANORTE         | BANORTE |
| bank_code  | BANOBRAS        | BANOBRAS |
| bank_code  | BANCREA         | BANCREA |
| bank_code  | AKALA           | AKALA |
| bank_code  | BANCOMEXT       | BANCOMEXT |
| bank_code  | VOLKSWAGEN      | VOLKSWAGEN |
| bank_code  | VE_POR_MAS      | VE POR MAS |
| bank_code  | MERCADO_PAGO_W  | Mercado Pago W |
| bank_code  | INTERCAM_BANCO  | INTERCAM BANCO |
| bank_code  | CAJA_TELEFONIST | CAJA TELEFONIST |
| bank_code  | CAJA_POP_MEXICA | CAJA POP MEXICA |
| bank_code  | BANJERCITO      | BANJERCITO |
| bank_code  | ACTINVER        | ACTINVER |
| bank_code  | PROFUTURO       | PROFUTURO |
| bank_code  | HIPOTECARIA_FED | HIPOTECARIA FED |
| bank_code  | CoDi_Valida     | CoDi Valida |
| bank_code  | BANCOPPEL       | BANCOPPEL |
| bank_code  | TESORED         | TESORED |
| bank_code  | INDEVAL         | INDEVAL |
| bank_code  | INBURSA         | INBURSA |
| bank_code  | CRISTOBAL_COLON | CRISTOBAL COLON |
| bank_code  | BAJIO           | BAJIO |
| bank_code  | BANXICO         | BANK OF MEXICO |
| bank_code  | KUSPIT          | KUSPIT |
| bank_code  | CREDIT_SUISSE   | CREDIT SUISSE |
| bank_code  | AZTECA          | AZTECA |
| bank_code  | AFIRME          | AFIRME |
| bank_code  | CIBANCO         | CIBANCO |
| bank_code  | BARCLAYS        | BARCLAYS |
| bank_code  | SPINOXXO        | Spin in OXXO |
| bank_code  | VALUE           | VALUE |
| bank_code  | VALMEX          | VALMEX |
| bank_code  | REFORMA         | REFORMA |
| bank_code  | PAGATODO        | PAGATODO |
| bank_code  | MULTIVA_CBOLSA  | MULTIVA CBOLSA |
| bank_code  | COMPARTAMOS     | COMPARTAMOS |
| bank_code  | JP_MORGAN       | JP MORGAN |
| bank_code  | EVERCORE        | EVERCORE |
| bank_code  | CREDICAPITAL    | CREDICAPITAL |
| bank_code  | BANSI           | BANSI |
| bank_code  | BANREGIO        | BANREGIO |
| bank_code  | BANKAOOL        | BANKAOOL |
| bank_code  | BANK_OF_AMERICA | BANK OF AMERICA |
| bank_code  | ABC_CAPITAL     | ABC CAPITAL |
| bank_code  | TRANSFER        | TRANSFER |
| bank_code  | STP             | STP |
| bank_code  | FONDO_FIRA      | FONDO (FIRA) |
| bank_code  | FOMPED          | FOMPED |
| bank_code  | BANCO_S3        | BANCO S3 |
| bank_code  | AUTOFIN         | AUTOFIN |
| bank_code  | UNAGRA          | UNAGRA |
| bank_code  | HSBC            | HSBC |
| bank_code  | DONDE           | DONDE |
| bank_code  | CONSUBANCO      | CONSUBANCO |
| bank_code  | BMONEX          | BMONEX |
| bank_code  | MONEXCB         | MONEXCB |
| bank_code  | BBVA_MEXICO     | BBVA MEXICO |
| bank_code  | BANSEFI         | BANSEFI |
| bank_code  | BANCO_FINTERRA  | BANCO FINTERRA |
| bank_code  | BANAMEX         | BANAMEX |
| bank_code  | ASP_INTEGRA_OPC | ASP INTEGRA OPC |
| bank_code  | SANTANDER       | SANTANDER |
| bank_code  | INVEX           | INVEX |
| bank_code  | MIFEL           | MIFEL |
| bank_code  | INVERCAP        | INVERCAP |
| bank_code  | GBM             | GBM |
| bank_code  | VECTOR          | VECTOR |
| bank_code  | SHINHAN         | SHINHAN |
| bank_code  | SCOTIABANK      | SCOTIABANK |
| bank_code  | SABADELL        | SABADELL |
| bank_code  | MIZUHO_BANK     | MIZUHO BANK |
| bank_code  | INMOBILIARIO    | INMOBILIARIO |
| bank_code  | BBASE           | BBASE |
| bank_code  | MUFG            | MUFG |
| bank_code  | FINCOMUN        | FINCOMUN |
| bank_code  | FINAMEX         | FINAMEX |
| bank_code  | CITI_MEXICO     | CITI MEXICO |
| bank_code  | NU_MEXICO       | Nu México Financiera |
| bank_code  |  KLAR_MXN               |    Klar Technologies       | 
| bank_code |   FONDEADORA              |  Fondeadora    |
| bank_code |   HEY_BANCO              | HEY BANCO     |
| bank_code | ACCENDO_BANCO | ACCENDO BANCO |
| bank_code | AMERICAN_EXPRESS | AMERICAN EXPRES |
| bank_code | ICBC | ICBC |
| bank_code | BANK_OF_CHINA | BANK OF CHINA |
| bank_code | REVOLUT_BANK | REVOLUT BANK |
| bank_code | ESTRUCTURADORES | ESTRUCTURADORES |
| bank_code | HDI_SEGUROS | HDI SEGUROS |
| bank_code | ALTOR | ALTOR |
| bank_code | CB_INBURSA | C.B. INBURSA |
| bank_code | CREDICLUB | CREDICLUB |
| bank_code | OPORMEX | OPORMEX |
| bank_code | TE_CREEMOS | TE CREEMOS |
| bank_code | SC_PROM_Y_OP | SC PROM Y OP |
| bank_code | CAPITAL_ACTIVO | CAPITAL ACTIVO |
| bank_code | BURSAMETRICA | BURSAMETRICA |
| bank_code | NVIO | NVIO |
| bank_code | CASHI_CUENTA | CASHI CUENTA |
| bank_code | MEXPAGO | MexPago |
| bank_code | ALBO | albo |
| bank_code | CUENCA | Cuenca |
| bank_code | COOPDESARROLLO | COOPDESARROLLO |
| bank_code | DEP_Y_PAG_DIG | Dep y Pag Dig |
| bank_code | CLIP | Clip |
| bank_code | PEIBO | Peibo |
| bank_code | FINCO_PAY | FINCO PAY |
| bank_code | FINTOC | FINTOC |
| bank_code | CLS | CLS |
| bank_code | BANCOBRO | BanCobro |

# 13. Error Codes

| Status Code | Description                                                              |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------|
| 200         | Success                                                                |
| 1000        | Internal Error                                                             |
| 1001        | IP not in merchant IP whitelist.                                                    |
| 1002        | Parameter Error                                                            |
| 1003        | Signature Error                                                            |
| 1004        | Interface currently unavailable for the merchant (Contact operations to verify: Merchant or App (Not exist\|Closed\|Product not configured)) |
| 1005        | Merchant does not exist.                                                        |
| 1006        | Current user IP is in the blacklist.                                                  |
| 1007        | Current user is in the blacklist.                                                   |
| 1008        | Merchant App does not exist.                                                      |
| 1009        | Payment product does not exist.                                                    |
| 1010        | Payment channel does not exist.                                                    |
| 1011        | Payment channel development not completed, temporarily unavailable.                                  |
| 1012        | Payment channel exception, please try again later.                                           |
| 1013        | High order volume, please try again later.                                               |
| 1014        | Duplicate order number.                                                        |
| 1015        | Insufficient app balance.                                                       |
| 1016        | Frequent order placement by the same user, please try again later.                                   |
| 1017        | Order record does not exist.                                                      |
| 1018        | Current amount not supported.                                                     |
| 1019        | Pay-in not enabled for the app's country.                                               |
| 1020        | Pay-out not enabled for the app's country.                                               |
| 1021        | Failure                                                                |
| 1036        | Interface not yet open.                                                        |
| 1037        | Currency not supported.                                                        |
| 1038        | Pay-in utr reporting error.                                                      |
| 9999        | Other errors.                                                             |
| 3000        | System maintenance, order placement suspended, please try again later.                                 |

---
# 14. Document Update Time
```
2026-12-10 17:29:57
```
