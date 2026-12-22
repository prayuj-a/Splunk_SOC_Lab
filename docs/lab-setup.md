# 🖥️ Lab Setup

## Confirmed inventory

| Component | Purpose |
| --- | --- |
| VMware | Runs this lab separately from the Proxmox/Wazuh environment |
| Windows Server 2016 | Windows endpoint with Wireshark |
| Ubuntu 22.04 Server | Splunk server |
| NetlabVM | Zeek/Suricata environment; replaces the separately configured Ubuntu sensor |
| REMnux | Linux analysis workstation |
| FLARE-VM | Windows analysis workstation |

Splunk is browser-accessible and apps are installed, according to my setup checklist.

## Configuration still to document

- VMware version and per-VM resource allocations.
- Splunk version, edition, installed app names, and versions.
- Sanitized virtual networking and intended traffic-capture method.
- NetlabVM services and whether exercises use live traffic, supplied PCAPs, or both.
- Collection method and validated data sources.

No live addresses, host identifiers, credentials, or remote-access configuration are published.

## Architecture status

A network diagram is deferred until configuration is verified. A list of installed VMs does not establish traffic mirroring, routing, isolation, or telemetry forwarding.

## First validation milestone

Demonstrate a permitted test event or dataset reaching Splunk with the expected timestamp, source type, and searchable fields. Record evidence and limitations before marking ingestion complete.
