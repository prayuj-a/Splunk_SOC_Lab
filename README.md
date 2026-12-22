# 🔎 Splunk SOC Investigation Lab
### My MYDFIR Learning Journey

![Splunk](https://img.shields.io/badge/SIEM-Splunk-000000?style=for-the-badge&logo=splunk&logoColor=white)
![VMware](https://img.shields.io/badge/Platform-VMware-607078?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-In%20Progress-d29922?style=for-the-badge)
![Focus](https://img.shields.io/badge/Priority-Current%20Focus-1679A7?style=for-the-badge)

---

## 🎯 Why I'm Building This

I'm working through MYDFIR's SOC Accelerator learning path and using this VMware lab to build practical skills in **Splunk searches, security-event analysis, network investigations, and incident reporting**.

My goal is to explain what happened, support my conclusions with evidence, and recommend an appropriate response. This repository will document my original work, troubleshooting, and lessons learned as I progress.

**This is my current primary lab.** My [Proxmox + Wazuh lab](https://github.com/prayuj-a/Wazuh_SOC_Lab) remains a separate project in progress.

## 🖥️ My Lab Environment

| VM / component | Role | Confirmed setup |
| --- | --- | --- |
| VMware | Virtualization platform | In use |
| Windows Server 2016 | Windows endpoint | VM available; Wireshark installed |
| Ubuntu 22.04 Server | Splunk host | Splunk accessible in a browser |
| NetlabVM | Zeek / Suricata analysis environment | Selected instead of a separately built sensor VM |
| REMnux | Linux analysis workstation | VM available |
| FLARE-VM | Windows analysis workstation | VM available |
| Splunk apps | Additional Splunk functionality | Installed; app names and versions pending documentation |

Windows Server 2016 is not assumed to be a domain controller. NetlabVM service health, traffic visibility, log forwarding, and Splunk ingestion remain pending verification.

## 🚦 Where I Am Now

- [x] Set up VMware and the listed lab VMs.
- [x] Access Splunk through a browser.
- [x] Install Splunk apps.
- [x] Install Wireshark on Windows Server 2016.
- [ ] Document sanitized VM configuration and app versions.
- [ ] Verify data collection, parsing, timestamps, and searchable events.
- [ ] Validate NetlabVM analysis inputs and outputs.
- [ ] Publish my first tested SPL searches.
- [ ] Complete and document the first investigation.

**Latest milestone:** initial environment setup reported complete. Investigation evidence has not yet been published.

## 🧪 What I'm Working Toward

| Workstream | What I want to demonstrate | Status |
| --- | --- | --- |
| Splunk fundamentals | Find relevant events, select time ranges, understand fields, and explain SPL | Planned |
| Authentication investigations | Assess failed/successful logins and distinguish suspicious activity from normal use | Planned |
| Network analysis | Compare packet observations with Zeek context and Suricata alerts | Planned |
| Endpoint investigations | Reconstruct activity using the telemetry actually available | Planned |
| Incident reporting | Present a timeline, supported findings, limitations, and recommended action | Planned |

These are portfolio goals, not an official MYDFIR syllabus or claims of completed exercises. Journal entries will follow the tasks I actually complete.

## 📚 Explore the Repository

| Section | Contents |
| --- | --- |
| [Lab setup](docs/lab-setup.md) | Inventory and configuration details awaiting validation |
| [Data sources](docs/data-sources.md) | Collection and parsing validation tracker |
| [Learning journal](learning-journal/README.md) | Progress and lessons in my own words |
| [Investigations](investigations/README.md) | Case-report index |
| [SPL searches](searches/README.md) | Tested searches and validation expectations |
| [Dashboards](dashboards/README.md) | Future dashboard exports and purpose |
| [Evidence](evidence/README.md) | Redacted screenshots and evidence conventions |
| [Report template](templates/investigation-template.md) | Reusable investigation structure |
| [Publishing notes](docs/publishing-notes.md) | Privacy and third-party material handling |

## 🛠️ How I'll Document Each Case

**Question → Data → Search → Findings → Decision → Next action**

Each case will distinguish observations from assumptions, explain alternative interpretations, and include limitations. Screenshots will support the report rather than replace it.

<details>
<summary>💡 What I want readers to learn from my work</summary>

- Why I chose a search and what its results mean.
- What initially looked suspicious and how I tested that interpretation.
- Where visibility was incomplete.
- What broke during the exercise and how I investigated it.
- What I would improve in the next investigation.

</details>

## 🙏 Learning Source

Learning guidance: [MYDFIR](https://www.mydfir.com/) and its [SOC Analyst course information](https://academy.mydfir.com/p/soc).

This is my personal learning portfolio, not an official MYDFIR repository. Course materials, answer keys, and restricted datasets are not redistributed here. Any future third-party artifacts will retain their attribution and applicable permissions.

---

[👨‍💻 Back to my GitHub profile](https://github.com/prayuj-a)
