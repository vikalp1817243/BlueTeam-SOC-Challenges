# Challenge 02 — The Caesar Beacon

**Challenge ID:** `KAVACH-BT-002`  
**Difficulty:** Easy  
**Focus:** DNS log triage and Caesar cipher decoding  

## Scenario

At 01:15 IST, the network monitor at **Vindhya HealthTech** flagged unusual outbound DNS activity from a finance workstation (`ws-fin-09`). While routine traffic consists of standard corporate and cloud lookups, a series of anomalous queries targeted subdomains under `exfil.vindhya-telemetry.example`.

Threat intel suspects the malware split an exfiltrated token across those subdomain labels and obfuscated the alphabetic characters with a **Caesar shift of +7**.

Inspect [evidence/dns_queries.log](evidence/dns_queries.log), reconstruct the exfiltrated string, and decode it to recover the flag (format: `KAVACH{...}`).

## Question

What is the flag?
