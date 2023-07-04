# v1.3

**ENDPOINT:** `https://new.invest-advisor.us/api/status-lead-timeframe`

**METHOD:** `GET`

**PARAMS:**
```
'token' = YOUR_ACCESS_TOKEN
'from'  = Unix timestamp - date from
'to'    = Unix timestamp - date to
```
**RESPONSE FORMAT:** `Content-Type: application/json; charset=UTF-8`

**RESPONSE EXAMPLE:**

Don't forget to pass the unique click id when you will send lead to `Lead[click_id]` to get it here
```json
{
    "status": "success",
    "data"  : [
        {
            "id"             : 123400,       // ID generated to lead by our system
            "clickId"        : "abc1230000", // ID provided by you on registration
            "email"          : "example0@gmail.com",
            "leadStatus"     : 12,           // DEPRECATED
            "leadStatusTitle": "FTD",        
            "callStatus"     : 1,
            "paymentStatus"  : 1             //  if ("paymentStatus" == 1) then it has deposit
        },
        {
            "id"             : 123401,
            "clickId"        : "abc1231111",
            "email"          : "example1@gmail.com",
            "leadStatus"     : 5,
            "leadStatusTitle": "Wrong info",        
            "callStatus"     : 0,
            "paymentStatus"  : 0
        }
    ]
}
```

**MAP of `callStatus`:**
```json
{
  "0": "Wait",
  "1": "Complete"
}
```

**MAP of `paymentStatus`:**
```json
{
  "0": "Wait",
  "1": "Complete"
}
```

----

_DEPRECATED:_

---

**MAP OF COMMON `leadStatus`:**  
```json
{
  "0": "New",
  "1": "Checked",
  "3": "Error",
  "4": "Test",
  "5": "Wrong info",
  "6": "Broker error",
  "7": "No answer",
  "8": "No potential",
  "9": "Call Back",
  "10": "No interested",
  "11": "Under age",
  "12": "FTD",
  "13": "Unknown status",
  "14": "Reassign",
  "15": "Language barrier",
  "16": "Decline",
  "17": "Interested lead",
  "18": "Potential lead"
}
```

But this map contain only common statuses. Unfortunately, it's impossible to map all possible statuses.
So, sometimes, if `leadStatus` = `13` then `leadStatusTitle` may be:
* either string `Unknown status`
* or String `<unexpected_status_title>`.
    * Example: `CallAgainPersonal`
    * Example: `Disqualified`
* or if API `v1.2.1` or lower (deprecated):
    * string `Not mapped: <unexpected_status_title>`.
        * Example: `Not mapped: CallAgainPersonal`
        * Example: `Not mapped: Disqualified`

**Example of cases when `leadStatus` = `13`:**

```json
{
    "status": "success",
    "data"  : [
        {
            "id"             : 123402,
            "clickId"        : "abc1232222",
            "email"          : "example2@gmail.com",
            "leadStatus"     : 13,                     // Note: when "leadStatus"="13", "leadStatusTitle" may be different
            "leadStatusTitle": "Unknown status",       // in this case - it is "Unknown status"
            "callStatus"     : 0,
            "paymentStatus"  : 0
        },
        {
            "id"             : 123403,
            "clickId"        : "abc1233333",
            "email"          : "example3@gmail.com",
            "leadStatus"     : 13,                         
            "leadStatusTitle": "CallAgainPersonal",    // but in this case - it is "CallAgainPersonal", while "leadStatus" still "13"
            "callStatus"     : 0,
            "paymentStatus"  : 0
        }
    ]
}
```
