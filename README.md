# Digital Forensics and Incident Response (DFIR) Learning Journey

A 12-month, hands-on learning and portfolio development journey focused on Digital Forensics and Incident Response (DFIR), Security Operations Centre (SOC) operations, and forensic investigations.

This repository documents my practical learning, laboratory exercises, investigation projects, technical notes, tools, findings and reports.

My long-term objective is to develop practical skills in digital forensics, incident response and security investigations.

## Repository Structure

### Foundations
- `month-01-foundations/` — Linux architecture, system administration, processes, services, networking and security fundamentals.

### Investigation Projects
- `01-linux-log-investigation/` — Project 01: Linux Security Log Investigation.
- `02-network-forensics/` — Project 02: Network Forensics Investigation.
- `03-soc-investigation/` — Project 03: SOC Incident Investigation.
- `04-digital-evidence/` — Project 04: Digital Evidence Examination.
- `05-end-to-end-dfir/` — Project 05: End-to-End DFIR Investigation.
- `06-windows-endpoint-investigation/` — Project 06: Windows Endpoint Investigation.

### Development and Automation
- `python-tools/` — Python scripts and automation exercises for DFIR tasks.

## Featured Investigation

### Project 06 — Windows Endpoint Investigation

A hands-on Windows Security Event Log investigation conducted in a controlled VirtualBox laboratory.

The project demonstrates:

- Windows Security event log acquisition using Event Viewer.
- Evidence transfer using OpenSSH and SCP.
- SHA-256 evidence integrity verification.
- Original evidence and working-copy management.
- EVTX examination using libevtx and `evtxexport`.
- Windows authentication event analysis.
- Investigation of Event IDs 4624 and 4625.
- Source-system discrepancy identification.
- Investigation documentation and reporting.

Project materials include acquisition procedures, analysis notes, a practice dataset, screenshots and an investigation report.

[Explore Project 06](06-windows-endpoint-investigation/README.md)

## Learning Progress

- [x] Month 1, Week 1 — Linux architecture and environment assessment.
- [ ] Month 1, Week 2 — Processes, services and system journal.
- [ ] Month 1, Week 3 — Windows operating system concepts.
- [ ] Month 1, Week 4 — Networking and security principles.
- [ ] Month 2 — Project 01: Linux Security Log Investigation.
- [ ] Month 3 — Project 02: Network Forensics Investigation.
- [ ] Month 4 — Project 03: SOC Incident Investigation.
- [ ] Month 6 — Project 04: Digital Evidence Examination.
- [ ] Month 7 — Python for DFIR automation.
- [ ] Months 10–11 — Project 05: End-to-End DFIR Investigation.

Project 06 is an additional Windows investigation exercise alongside the planned 12-month learning sequence.

## Tools and Technologies

Tools used or explored throughout the learning journey include:

- Kali Linux
- Windows 10
- Oracle VirtualBox
- Linux command-line utilities
- Git and GitHub
- Python
- OpenSSH and SCP
- libevtx
- Wireshark
- Digital forensic and incident response utilities

Tools are introduced as needed for individual investigation tasks.

## Learning Approach

Each investigation aims to document:

1. Investigation objectives and scope.
2. Laboratory and evidence preparation.
3. Evidence acquisition and preservation.
4. Examination methodology and tools.
5. Analysis and interpretation.
6. Findings and investigative limitations.
7. Technical documentation and reporting.

The emphasis is on understanding tools, constructing and executing commands, interpreting results and explaining investigative decisions rather than simply copying commands.

## Evidence and Privacy

Public materials are intended for educational use. Personal identifiers and sensitive information should be anonymised before publication.

Original evidence and unredacted working files are retained separately in the private laboratory archive. Public practice datasets are educational derivatives and should not be represented as original forensic evidence.

## Repository Objective

To build a practical, verifiable DFIR portfolio demonstrating continuous learning, technical competence, investigative reasoning, evidence handling and professional reporting.