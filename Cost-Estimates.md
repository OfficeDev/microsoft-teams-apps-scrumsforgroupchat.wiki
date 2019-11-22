## Assumptions

The estimate below assumes:

-   Scrum Status bot is installed in ~500 group chats
-   1 scrum is running each day in each group chat 

## [](/wiki/costestimate#sku-recommendations)SKU recommendations

The recommended SKUs for a production environment are:
-   App Service: Standard (S1)

## [](/wiki/costestimate#estimated-load)Estimated load

**Number of Scrum updates**: 500 group chats * 1 update/day * 20 users/group chat (max.) = 10,000 scrum updates every day

**Data storage**: 1 GB max

**Table data operations**:

-   Bot
    -   (number of group chats * number of start/end scrum * number of days/month)  =  500 * 10 * 31 = 1,55,000 storage operations per month

## [](/wiki/costestimate#estimated-cost)Estimated cost

**IMPORTANT:**  This is only an estimate, based on the assumptions above. Your actual costs may vary.

Prices were taken from the  [Azure Pricing Overview](https://azure.microsoft.com/en-us/pricing/)  on 15 November 2019, for the West US 2 region.

Use the  [Azure Pricing Calculator](https://azure.com/e/4ce8461223f440cf93db7760868fabcf)  to model different service tiers and usage patterns.


|  Resource |  Tier |  Load |  Monthly price |   
|---|---|---|---|
|  Storage account (Table)| Standard_LRS|< 1GB data, 1,60,000 operations|  $0.05 + $0.01 = $0.06 |
|  Bot Channels Registration | F0  |  N/A | Free  |
|Application Insights (Bot)||< 5GB data|(free up to 5 GB)|
|App Service Plan|S1|744 hours|$74.40|
|**Total**|||**$74.46**|









