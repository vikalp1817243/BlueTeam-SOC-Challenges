# Solution Overview — Challenge 02 (The Caesar Beacon)

## Mechanism Summary

This challenge combines DNS exfiltration log triage with a classical substitution cipher. Malware often encodes stolen tokens into `NXDOMAIN` subdomain labels to blend in with outbound DNS traffic, while shifting alphabetic characters by a fixed offset to evade simple string-matching rules.

## High-Level Steps

1. **Filter anomalous DNS queries:** Search [../evidence/dns_queries.log](../evidence/dns_queries.log) for `exfil.vindhya-telemetry.example` (or `NXDOMAIN` responses from `ws-fin-09`) in chronological order.
2. **Extract the subdomain chunks:** Collect the leftmost label from each matching query.
3. **Reverse the Caesar shift:** Shift every alphabetic character backward by 7 (`-7 mod 26`), leaving digits unchanged.
4. **Assemble the flag:** Format the decoded prefix and underscore-separated segments into `KAVACH{<flag_placeholder>}`.
