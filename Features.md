# Certificates
Websites will have their certificates checked for validity.

# Ports
Websites will be checked for open ports on their web servers, "safe" ports such as (80, 443) will only be shown to the user. More dangerous ports such as (22) will be highlighted and the user will be alerted.

# Safety Analysis
Websites will be run against Google's [Safe Browsing API](https://developers.google.com/safe-browsing) to check for any threats.

# Monitoring
Websites will be scanned on initial addition, then every 12 hours thereafter.

# Alerting
Users will be sent notifications via enabled agents (Email & Discord for now) for dangerous website status changes. This can include a dangerous port being opened or a certificate nearing expiry.
