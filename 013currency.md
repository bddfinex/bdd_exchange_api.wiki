# Acquire Currency List
* Request description: Acquire real-time currencies
* Request type: GET
* Signature required: No
* Request Url:https://api.bddfinex.com/public/currencies
* Example:
``````
# Request
GET https://api.bddfinex.com/public/currencies
# Response
{
    "status": 0,
    "data": [
        "USDT",
        "BTC",
        "ETH"
    ]
}

``````