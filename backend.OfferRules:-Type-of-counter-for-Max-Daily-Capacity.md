There are exist 2 ways to count Leads for `Max Daily Capacity` ([image](https://github.com/Adsirio/invest-advisor-docs/assets/4169621/56999ef3-4710-4627-9e95-b54c0d1b4493)):
1. "`Offer Rule` counter";
2. "`Destination` counter".

### Use case for "`Offer Rule` counter":

For example today destination `OneClick` want:
* ES `15`;
* DE `15`;
* CH `15`.

Solution:
1. Create 3 `Offer Rules` with next config ([image](https://github.com/Adsirio/invest-advisor-docs/assets/4169621/d8e17f0d-ff88-497c-bb0e-0df325590bfa)):
    * assign at least 1 destination `OneClick`;
    * set `Max Daily Capacity` = `15` for `OneClick`;
    * Choose "`Offer Rule` counter" *(enabled by default)*.

That's all. It's not necessary to set total limit `45` for whole `OneClick` at page [Destination API](https://manager.invest-advisor.us/client).