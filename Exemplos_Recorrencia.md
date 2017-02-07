#Recurring

|Method|Resource|Notes|
|---	|---	|---	|
|PUT|/recurring/{identifier}|Generate an OTPassword for the client.|
|POST|/recurring/authorize/{identifier}|Authorize your application to use OCTB with the user recurringToken value.|
|POST|/recurring/payment|Creates and executes an approved payment in the system.|
|PUT|/recurring/cancel/{identifier}|Cancel the OCTB relationship token.|

####Here are some samples resquest and responses of the Recurring API using fiddler:
<br/>

##Requests

**Valid PUT request at /recurring/{identifier}:**
```
PUT /recurring/+5511XXXXXXXXX HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Content-Type: application/json; charset=utf-8
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…
Content-Length: 2

```
<br/>

**Valid POST request at /recurring/authorize/{identifier}:**
```
POST /recurring/authorize/+5511XXXXXXXXX HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Content-Type: application/json; charset=utf-8
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…
Content-Length: 8

"724235"
```
<br/>

**Valid POST request at /recurring/payment request:**
```
POST /recurring/payment HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Content-Type: application/json; charset=utf-8
Authorization: Bearer BNACateSkXmuLt5wKCp2PktcYYMRH5zZtugL0L4WeCpu1079Am…

{
    "brandId": 1,
    "recurringToken": "a8bda4da3da00a4f6829c4ad6812a5bbb922ce2b75827f0d1…",
    "identifier": "+5511XXXXXXXXX",
    "transaction": {
          "amount": 2.50,
          "currencyCode": "BRL",
          "description": "Compra com 1 Click"
    }
}
```
> _brandId and currencyCode are optional._
<br/>

**Valid PUT request at /recurring/cancel:**
```
PUT /recurring/cancel/+5511XXXXXXXXX HTTP/1.1
Host: api.sandbox.inpdv.com.br 
Content-Type: application/json
Authorization: Bearer cjXOVgtXnfvt1y18uzKkgpSb6aukJwoVSSBZ_TBHey…
Content-Length: 0

```
<br/>

## Responses

**Success PUT response from /recurring/{identifier}:**
```
HTTP/1.1 200 OK
```
<br/>

**Success POST response from /recurring/authorize/{identifier}:**
```
HTTP/1.1 200 OK
Content-Length: 130
Content-Type: application/json; charset=utf-8

"a8bda4da3da00a4f6829c4ad6812a5bbb922ce2b74c8e2a5515e822faf6c03ddc65a7f018…"
```
<br/>

**Wrong OTPassowrd PUT response from /recurring/authorize/{identifier}:**
```
HTTP/1.1 400 Bad Request
Content-Length: 130
Content-Type: application/json; charset=utf-8

{
    "code":16,
    "codeDescription":"ValidationTokenMisMatch",
    "extendedProperties":
    {
        "mS_LoggedBy":[{}]
    },
    "message":"token does not match"
}
```
<br/>

**Success POST response from /recurring/payment response:**
```
HTTP/1.1 200 OK
Content-Length: 186
Content-Type: application/json; charset=utf-8

{
    "id":"c3d6f7e5-1623-45b0-a581-c1f47f201816",
    "status":"Finished",
    "amount":2.50,
    "links":[{"href":"https://inpdv-api-hmg.azurewebsites.net/payments/c3d6f7e5-1623-45b0-a581-c1f47f201816"}]
}
```
<br/>

**Success PUT response from /recurring/cancel:**
```
HTTP/1.1 200 OK
Content-Length: 0

```
<br/>