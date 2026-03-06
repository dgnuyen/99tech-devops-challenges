Provide your solution here:
# Troubleshooting High Disk Usage on an NGINX Load Balancer VM

## Scenario

A VM running Ubuntu 24.04 with 64GB storage is reporting **99% disk
usage**. The VM only runs **NGINX as a load balancer**.

Because it does not store application data, high disk usage likely comes
from: - logs - temporary files - cache - system logs - crash dumps

------------------------------------------------------------------------

# Step 1 -- Confirm Disk Usage

Check disk usage:

``` bash
df -h
```

Check inode usage:

``` bash
df -i
```

------------------------------------------------------------------------

# Step 2 -- Identify Large Directories

Find top directories:

``` bash
sudo du -h --max-depth=1 / | sort -hr
```

Then inspect `/var`:

``` bash
sudo du -h --max-depth=1 /var | sort -hr
```

Common large paths:

    /var/log
    /var/cache
    /tmp
    /var/lib

------------------------------------------------------------------------

# Root Cause 1 -- NGINX Access Logs

## Cause

If **logrotate is missing or misconfigured**, access logs grow
indefinitely.

Example:

    /var/log/nginx/access.log 40GB

## Impact

-   Disk fills to 100%
-   NGINX cannot write logs
-   OS instability

## Recovery

``` bash
sudo truncate -s 0 /var/log/nginx/access.log
```

or

``` bash
sudo rm /var/log/nginx/access.log
sudo systemctl reload nginx
```

Force rotation:

``` bash
sudo logrotate -f /etc/logrotate.conf
```

## Prevention

Example config:

    /etc/logrotate.d/nginx

    /var/log/nginx/*.log {
        daily
        rotate 14
        compress
        delaycompress
        missingok
        notifempty
    }

------------------------------------------------------------------------

# Root Cause 2 -- Debug Logging

NGINX may run in debug mode:

    error_log /var/log/nginx/error.log debug;

## Recovery

Change to:

    error_log /var/log/nginx/error.log warn;

Reload nginx:

``` bash
sudo systemctl reload nginx
```

------------------------------------------------------------------------

# Root Cause 3 -- Systemd Journal Logs

Check usage:

``` bash
journalctl --disk-usage
```

Clean logs:

``` bash
sudo journalctl --vacuum-size=500M
```

Limit size:

    /etc/systemd/journald.conf
    SystemMaxUse=1G

------------------------------------------------------------------------

# Root Cause 4 -- Cache or Temp Files

Locations:

    /var/cache/nginx
    /tmp
    /var/tmp

Cleanup:

``` bash
sudo rm -rf /var/cache/nginx/*
sudo systemctl restart nginx
```

------------------------------------------------------------------------

# Root Cause 5 -- Core Dumps

Check:

``` bash
ls -lh /var/lib/systemd/coredump
```

Cleanup:

``` bash
sudo rm -rf /var/lib/systemd/coredump/*
```

------------------------------------------------------------------------

# Emergency Recovery

If disk is completely full:

``` bash
truncate -s 0 /var/log/nginx/access.log
```

Check disk again:

``` bash
df -h
```

------------------------------------------------------------------------

# Long-Term Prevention

-   Enable **logrotate**
-   Send logs to **CloudWatch / ELK / Loki**
-   Set monitoring alerts at **70%, 85%, 95%**
-   Implement log retention
-   Consider automatic disk expansion

------------------------------------------------------------------------

# Summary

  Root Cause                Likelihood   Impact
  ------------------------- ------------ ------------------
  NGINX logs not rotating   High         Disk full
  Debug logging             Medium       Rapid growth
  Systemd journal logs      Medium       Hidden usage
  Cache/temp files          Medium       Temporary spikes
  Core dumps                Low          Large files
