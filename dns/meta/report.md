# Meta DNS Maintenance Report

Generated: `2026-12-17T10:25:48Z`

## DNS lifecycle

| State | Hosts |
|---|---:|
| Active | 56 |
| Pending | 2 |
| Suspect | 1 |
| Quarantine | 0 |
| Excluded | 0 |
| Expired | 28 |

## HTTPS/TLS observation

| State | Hosts |
|---|---:|
| Alive | 54 |
| Unknown | 0 |
| Suspect | 0 |
| Dead | 2 |

## Stability window

The score is based on measured HTTPS/TLS checks within the configured calendar-day window. SKIPPED observations are excluded.

Measured hosts: **56**
Average stability: **96.4%**

## Current HTTPS/TLS failures

| Type | Hosts |
|---|---:|
| TIMEOUT | 2 |

### Failure details

| Hostname | State | Since | Observations | Last error | IPv4 | Stability | Samples |
|---|---|---|---:|---|---|---:|---:|
| `msgin-regional.vvv.facebook.com` | dead | `2026-08-27T00:00:46Z` | 337 | TIMEOUT | 173.252.82.250, 173.252.87.251, 66.220.149.251 | 0.0 | 24 |
| `smtpin.vvv.facebook.com` | dead | `2026-08-21T08:46:23Z` | 360 | TIMEOUT | 173.252.82.250, 173.252.87.251 | 0.0 | 24 |

## Discovery

Discovery state updated: `2026-12-17T10:25:48Z`

## Notes

- Public active DNS file: `Meta_DNS`.
- DNS lifecycle is time-based and does not depend on how many times per day the workflow runs.
- Hostname policy exclusions are semantic decisions and are tracked separately from DNS quarantine.
- HTTPS/TLS health is observational and never removes a hostname from the public DNS file.
