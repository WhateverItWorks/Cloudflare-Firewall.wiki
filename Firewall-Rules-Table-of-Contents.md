Rule Name | File Name | Action | What For
---- | ---- | ---- | ----
General (UPDATED!) | [rules.ssl](https://github.com/WhateverItWorks/Cloudflare-Firewall/blob/main/rules.ssl) | Manually Add | Peformance, User Experience, DDOS Protection, Crawlers<br>
Common Country (UPDATED!) | [common-country.rules](https://github.com/WhateverItWorks/Cloudflare-Firewall/blob/main/common-country.rules) | Block | Only Allow Country's Who Won't Pass Much Malicous Traffic.<br>
Good ASN List (NEW!) | [asn.rules](https://github.com/WhateverItWorks/Cloudflare-Firewall/blob/main/asn.rules) | Manage Challenge | Captcha Good ASN List Of Most Known Proxyscraping Sites.<br>
Bad ASN List (UPDATED!) | [bad-asn.rules](https://github.com/WhateverItWorks/Cloudflare-Firewall/blob/main/bad-asn.rules) | Block | Block Bad ASN List Of Most Known Proxyscraping Sites.<br>
Threat Score (UPDATED!) | [threatscore.rules](https://github.com/WhateverItWorks/Cloudflare-Firewall/blob/main/threatscore.rules) | Block | Block Bad Threats Flagged By Cloudflare<br>
Request Method | [request-method.rules](https://github.com/WhateverItWorks/Cloudflare-Firewall/blob/main/request-method.rules) | Block | Block POST & HEAD Request's Only Allow GET Request's Unless Needed.<br>
User Agents (NEW!) | [user-agents.rules](https://github.com/WhateverItWorks/Cloudflare-Firewall/blob/main/user-agents.rules) | Block | Block Known User-Agents <br>
mTLS-enforced authentication (NEW!) | [mTLS-enforced.rules](https://github.com/WhateverItWorks/Cloudflare-Firewall/blob/main/mTLS-enforced.rules) | Block | Block requests from devices without a valid known client SSL/TLS certificate. <br>
Zone lockdown (NEW!) | [zone-lockdown.rules](https://github.com/WhateverItWorks/Cloudflare-Firewall/blob/main/zone-lockdown.rules) | Block | Allow only specific IP addresses to access certain URLs such as an admin or protected area on your website. <br>
Expressions (Part 1) (NEW!) | [expressions.rules](https://github.com/WhateverItWorks/Cloudflare-Firewall/blob/main/expressions.rules) | Block | This Expressions are highly recommended for Node.js applications based on frameworks like Express. <br>
Expressions (Part 2) (NEW!) | [expressions2.rules](https://github.com/WhateverItWorks/Cloudflare-Firewall/blob/main/expressions2.rules) | Block | This Expressions are highly recommended for Node.js applications based on frameworks like Express. <br>

## Cloudflare Dashboard Examples v1 (OLD): 
![](https://media.discordapp.net/attachments/819747919581675530/829677841292460042/unknown.png) 
![](https://media.discordapp.net/attachments/819747919581675530/829678093706592276/unknown.png) 
![](https://media.discordapp.net/attachments/819747919581675530/829678478278000650/unknown.png) 
![](https://media.discordapp.net/attachments/819747919581675530/829678903131897906/unknown.png) 

## Examples v2: 
```
soon...
```