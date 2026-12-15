# Verification Results

| Evidence | Command / check | Observed result |
|---|---|---|
| Page 1 Windows client | `ipconfig` | `10.0.0.2`, mask `255.0.0.0`, gateway `10.0.0.1` |
| Page 1 Windows client | `ping 8.8.8.8` | 4 sent, 3 received, 1 lost; 25% loss; average 2 ms |
| Page 2 Windows client | `ipconfig` | `10.0.0.3`, mask `255.0.0.0`, gateway `10.0.0.1` |
| Page 2 Windows client | `ping 8.8.8.8` | 4 sent, 4 received, 0 lost; 0% loss; average 2 ms |
| Browser on both pages | Google homepage visible | Website page displayed |

## Interpretation
- Client 1 reached `8.8.8.8` for three of four echo requests; one request was lost.
- Client 2 received all four echo replies in the captured test.
- Google homepage visibility provides separate browser-access evidence.
- Ping to an IP address does not independently verify DNS resolution.

## Not established by the screenshots
The reason for the first test's packet loss, router configuration, route selection, NAT behavior, and DNS configuration are not shown.
