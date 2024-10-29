# v1.2.3

### **`CURL/PHP`** [InvestAdvisorApi.php](https://github.com/Adsirio/invest-advisor-docs/blob/main/InvestAdvisorApi.php)

***

**ENDPOINT:** `https://new.doctorback.net/api/royal?token=YOUR_ACCESS_TOKEN`
> Param `token` can be sent:
> * as `GET` param
> * as `POST` param
> * as header

**METHOD:** `POST`

**BODY PARAMS:**
| Name | Type | | Description
| ---------------- | ------- | --------- | ----
| `Lead[firstname]`     | string | **required** |
| `Lead[lastname]`      | string | **required** |
| `Lead[country]`       | string | **required** | `ISO 3166-1 alpha-2` (e.g. `US`, `DE`)
| `Lead[ip]`            | string | **required** | valid for country code
| `Lead[phoneNumber]`   | string | **required** | With country code (e.g. `+4300000000000`) ([E.123 international notation](https://en.wikipedia.org/wiki/E.123))
| `Lead[email]`         | string | **required** |
| `Lead[offer_rule_offer_id]` | integer | **required** | You will be provided with proper `offer_rule_offer_id` by our manager. Use it here
| `Lead[funnel_url]` | string | **required** |
| `Lead[funnel_name]` | string | **required** |
|    | 
| `Lead[test]` | int | optional | set `1` for test
| `Lead[ua]` | string | optional | The `User-Agent` header from the user's request
| `Lead[oi]` | string | optional | Offer Info. Description of the funnel and user flow. Example: The client has registered by this link after he saw a Banner/Ad on some site/Pop up/Blog, which promoted a make money concept. Or the offer name, minimum first deposit amount, etc.
| `Lead[c]`  | string | optional | Any comment that might help the broker. Example: Married, sex, etc.
| `Lead[so]` | string | optional | Funnel ID
| `Lead[click_id]` | string | optional |
| `Lead[query_keyword]` | string | optional | The user's search query in Google
| `Lead[questionnaire]` | string | optional | Questionnaire string of answers
| `Lead[other]`         | string | *deprecated* | offer or campaign id example `offer_id=123`. You will be provided with proper `offer_id` by our manager.

**REQUEST Example:**
```json
{
    "Lead": {
        "firstname":           "test",
        "lastname":            "test",
        "phoneNumber":         "+4300000000000",
        "email":               "test.20230905.11251@gmail.com",
        "country":             "GB",
        "ip":                  "195.206.183.1",
        "offer_rule_offer_id": "123456",
        "funnel_url":          "test.page.com",
        "funnel_name":         "Test Crypto Funnel",

        "test":                1
    }
}
```

**RESPONSE FORMAT:** `Content-Type: application/json; charset=UTF-8`

**RESPONSE ON SUCCESS:**
```json
{
  "status":  "success",
  "message": "Success request",
  "errors":  [],
  "link":    "<redirect_url_for_autoligin>",
  "id":      123400,
}
```

**RESPONSE ON FAIL:**
* Example #1:
    ```json
    {
      "status": "error",
      "message": "Token not exist",
      "errors": {
        "token": "Token not exist"
      }
    }
    ```
* Example #2:
    ```json
    {
      "status": "error",
      "message": "Data not loaded to model",
      "errors": {
        "firstname": [
          "Username is required.",
          "Some another error"
        ],
        "email": [
          "Email address is invalid."
        ]
      }
    }
    ```
* Example #3:
    ```json
    {
        "status": "error",
        "message": "ADV error",
        "errors": {
            "adv": "error 0",
            "0": "error 1",
            "1": "error 2"
        }
    }
    ```
