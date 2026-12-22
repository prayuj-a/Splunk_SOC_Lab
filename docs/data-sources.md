# 📥 Data Source Validation

All entries below are candidates for validation, not confirmed ingestion.

| Candidate source | Questions to resolve | Status |
| --- | --- | --- |
| Windows events | Which channels, collection method, index, and sourcetype? | Pending |
| Zeek output | Which input traffic or PCAP, log types, and ingestion method? | Pending |
| Suricata output | Is analysis running, what input is observed, and how are alerts ingested? | Pending |
| Course exercise data | Is analysis/publication permitted, and what schema is provided? | Pending |

For each validated source, record a sanitized example, event time and timezone, ingestion time, field extraction, expected event count, and known gaps.

Keep live monitoring distinct from offline PCAP analysis. Installing a sensor VM alone does not prove it can observe another VM's traffic.

No indexes, sourcetypes, forwarding agents, or Enterprise Security functionality are assumed from browser access or app installation.
