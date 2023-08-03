## `Max Daily Capacity` at [Destination API](https://manager.invest-advisor.us/client):
E.g. you have several `Offer Rules` containing `Destination_1`.

And you decided to increase/decrease contract to `100` leads/day with `Destination_1`.

**Solutions:**
1. EITHER go to each `Offer Rule` and set `Max Daily Capacity`=`100`.
    * what is not handy if many `Offer Rules`
2. OR at [Destination API](https://manager.invest-advisor.us/client) set `Max Daily Capacity`=`100` once

---
---

# Counter Types

There are exist 2 ways how to **count** Leads for `Max Daily Capacity` ([image](https://github.com/Adsirio/invest-advisor-docs/assets/4169621/56999ef3-4710-4627-9e95-b54c0d1b4493)):
1. "`Offer Rule` counter";
2. "`Destination` counter".

---
## 1. "`Offer Rule` counter":

For example today destination `Destination_2` want:
* ES `15`;
* DE `15`;
* CH `15`.

**Solution:**
1. Create 3 `Offer Rules` with next config ([image](https://github.com/Adsirio/invest-advisor-docs/assets/4169621/98891ec3-bd91-431c-af96-d6fc809692a6)):
    1. assign at least 1 destination `Destination_2`;
    2. set `Max Daily Capacity` = `15` for `Destination_2`;
    3. Choose "`Offer Rule` counter".

That's all. It's not necessary to set total limit `45` for whole `Destination_2` at page [Destination API](https://manager.invest-advisor.us/client).

---
## 2. "`Destination` counter":

*Really I can't imagine good example... I don't know for what you need this behavior :) So pls write your use case, to ensure that `Offer Rules` you will create - will work as you expect.*