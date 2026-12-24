# Splunk_Dashboard
Splunk Dashboard screenshot 
# Kali Linux Auth & SSH Monitoring in Splunk

![Splunk SSH Detection Dashboard](splunk-ssh-dashboard.png)

## Overview
- **Data sources:** `/var/log/auth.log` (`linux_secure`) and `/var/log/dpkg.log.1` (`linux:dpkg`)
- **Detection goal:** Flag source IPs generating more than 10 failed SSH logins inside a 5-minute window.
## Detection Query (SPL)
SPL index=main "Failed password" | rex "from (?<src_ip>\d+\.\d+\.\d+\.\d+)" | bin _time span=5m | stats count by _time src_ip | where count > 10
