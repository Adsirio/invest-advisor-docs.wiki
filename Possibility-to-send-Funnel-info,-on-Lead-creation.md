## Instructions:
When provider send lead to us, among other params he send the `other` param. (e.g. it has next value `offer_id=67700007`).

Now he can append additional info here:
* `funnelName`  - default value, if missed - `bitcoin_car`
* `funnelUrl`   - default value, if missed - `https://investire-in-azioni.com/ntw-adv-01`
 
---
**Example:**
1. Provider sent **full funnel info**. Use symbol `&` as separator:
    * `other`: `offer_id=67700007&funnelName=Great Start Up!&funnelUrl=https://my.website.com/good-page`
    * Result:
        * `funnelName`: `Great Start Up!`
        * `funnelUrl`: `https://my.website.com/good-page`

---       
**Advanced examples:**
1. Provider sent **only funnel name**: 
    * `other`: `offer_id=67700007&funnelName=Great Start Up!`
    * Result:
        * `funnelName`: `Great Start Up!`
        * `funnelUrl`: `https://investire-in-azioni.com/ntw-adv-01`    - _was used our default value_
3. Provider sent **only funnel URL**: 
    * `other`: `offer_id=67700007&funnelUrl=https://my.website.com/good-page`
    * Result:
        * `funnelName`: `bitcoin_car`           - _was used our default value_
        * `funnelUrl`: `https://my.website.com/good-page`    
4. Provider **didn't sent** any funnel info: 
    * `other`: `offer_id=67700007`
    * Result:
        * `funnelName`: `bitcoin_car`                                  - _was used our default value_
        * `funnelUrl`: `https://investire-in-azioni.com/ntw-adv-01`    - _was used our default value_

---
**Only next clients support this feature:**
- [x] `Algo-Affiliates`
- [x] `PERSEVA`

This list can be extended. Ask tech support.
