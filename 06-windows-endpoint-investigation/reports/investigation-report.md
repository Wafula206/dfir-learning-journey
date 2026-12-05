# DFIR-001 — Windows Endpoint Investigation Report

## 1. Case Information

- Case ID: DFIR-001
- Evidence ID: DFIR-001-E01
- Investigation type: Windows Security Event Log Examination
- Investigator: Analyst
- Examination platform: Kali Linux
- Evidence source: Windows 10 Security Event Log
- Source computer identified in the investigation: HOST_A
- Investigation date: 5 December 2026
- Environment: Controlled digital forensics training laboratory

## 2. Investigation Objective

Examine the acquired Windows Security event log to identify authentication-related activity, examine failed logons, establish relevant event timelines, verify evidence integrity and document any evidence limitations.

## 3. Evidence Acquisition and Integrity

The Windows Security event log was exported using Windows Event Viewer through the Save All Events As function.

The exported file was transferred to the Kali investigation system using SCP over SSH.

Evidence file: `Security.evtx`

File size: 8,458,240 bytes

Original evidence location:
`evidence/Security.evtx`

Working copy:
`working/Security-working.evtx`

SHA-256:

`561debb472fd24988ed4d431ed50ebba49d8808804737f643d3c4d3cdb7dcd76`

The SHA-256 hash calculated on Windows matched the hash calculated on Kali. The working copy also produced the same hash as the acquired evidence file.

The original evidence file was retained separately from the working copy. Read-only permissions were applied to the acquired file as a basic preservation precaution.

The matching hashes establish content consistency between the compared files. They do not independently establish the completeness or authenticity of the original Windows event log.

## 4. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Windows Event Viewer | Exported the Windows Security event log in EVTX format |
| OpenSSH (`ssh` / `scp`) | Secure transfer of the exported evidence from Windows to Kali |
| Kali Linux Rolling 2026.1 | Primary forensic examination environment |
| Oracle VirtualBox 7.2.6 | Hosted the Windows 10 virtual machine |
| libevtx / `evtxexport` 20251118 | Parsed the EVTX evidence and converted it into XML |
| GNU Coreutils (`sha256sum`) | Calculated and verified SHA-256 hashes |
| GNU Coreutils (`stat`) | Examined evidence-file metadata |
| GNU `grep` | Searched event records and counted matching Event IDs and computer names |
| `file` utility | Identified the EVTX file format |
| Mousepad | Created and edited investigation documentation |

The examination was performed on a working copy of the original EVTX evidence. The original acquired evidence was retained separately.

## 5. Supporting Screenshots

The following screenshots provide supporting documentation of the investigation workflow.

| Screenshot | Description |
|---|---|
| 01-windows-event-viewer.png | Windows Security event log used as the evidence source |
| 02-exported-evtx-file.png | Exported Security.evtx file in its original Windows location |
| 03-acquisition-record.png | Kali acquisition record documenting evidence transfer and hash comparison |
| 04-tool-versions.png | Investigation environment and installed tool versions |
| 05-evtx-parsing.png | EVTX parsing using libevtx and the resulting XML output |
| 06-evidence-file-identification.png | EVTX file identification and metadata examination |
| 07-event-analysis.png | Event record counts and computer-name discrepancy counts |
| 08-hash-verification.png | Final SHA-256 verification of case files |

Screenshots are supporting documentation and do not replace the original evidence files or acquisition records.

## 4. Examination Methodology

The examination was conducted on a working copy of the EVTX evidence.

The `libevtx` utility `evtxexport` was used to convert the EVTX file into XML format for examination.

The following checks were performed:

- File type identification.
- SHA-256 integrity verification.
- Event record counting.
- Event ID identification.
- Authentication event examination.
- Logon type inspection.
- Computer-name consistency examination.
- Documentation of observations and limitations.

The parsed XML was retained as a derivative analysis file and was not treated as original evidence.

## 5. Examination Results

### 5.1 Event Record Overview

The parsed XML contained 12,262 event records.

The final observed Event Record ID was 12,262. The EVTX file identification output reported the next record number as 12,263.

These observations are consistent with the parsed record count.

### 5.2 Computer-Name Discrepancy

Two computer names were identified:

| Computer name | Number of records |
|---|---:|
| HOST_B | 154 |
| HOST_A | 12,108 |
| Total | 12,262 |

The first observed record associated with HOST_B was Record ID 1.

The last observed record associated with that computer name was Record ID 154.

Record ID 155 was associated with HOST_A.

The reason for the differing computer names has not been established. The computer-name field alone does not establish whether the records originated from separate physical computers.

This discrepancy is an important evidence limitation and must be resolved before attributing every record to a single endpoint.

### 5.3 Successful Logons — Event ID 4624

A total of 482 Event ID 4624 records were identified.

These represent successful logon events. They do not necessarily represent 482 human interactive sign-ins because Windows records different types of logons, including service and system activity.

The records require contextual examination before any individual event can be classified as suspicious.

### 5.4 Failed Logons — Event ID 4625

Two Event ID 4625 records were identified.

**Record ID 4907**

- Timestamp: 1 December 2026, 23:21:17 EAT
- Logon type: 2 — Interactive
- Subject account: HOST_A$
- Subject SID: S-1-5-18
- Target username: Not recorded
- Status: 0xc000006d
- Substatus: 0xc0000380

The event records a failed interactive-type logon. The target account was not identified in the available fields, and the precise failure cause has not been established.

The event does not independently establish that a human user attempted an interactive sign-in.

**Record ID 7716**

- Timestamp: 4 December 2026, 21:30:47 EAT
- Logon type: 3 — Network
- Subject account: analyst
- Target account: Guest
- Status: 0xc000006e
- Substatus: 0xc0000072

The event records a failed network-type logon targeting the Guest account.

The Guest account was observed to be disabled in Windows Local Users and Groups. This corroborates the disabled-account explanation for the failed logon.

The available evidence does not establish malicious intent or identify the person or process responsible.

## 6. Timeline Summary

| Date and time (EAT) | Event ID | Record ID | Observation |
|---|---:|---:|---|
| 1 Dec 2026, 23:21:17 | 4625 | 4907 | Failed interactive-type logon; target not identified |
| 4 Dec 2026, 21:30:47 | 4625 | 7716 | Failed network logon targeting disabled Guest account |

The two failures are separated by several days. No causal relationship between them has been established.

## 7. Evidence Limitations

1. The exported Security log contains records with two different computer names.
2. The origin and collection history of the records associated with HOST_B remain unresolved.
3. Event logs alone do not establish the identity or intent of the person responsible for an event.
4. The first failed logon does not identify its target account.
5. The investigation relies on the exported Security log and supporting observations. No independent disk image or additional endpoint evidence was examined.
6. Matching hashes demonstrate content consistency, not independent proof of evidence authenticity or completeness.

## 8. Conclusion

The examination identified 12,262 parsed Security event records, including 482 successful logon events and two failed logon events.

One failed logon targeted the disabled Guest account and was consistent with an account-disabled authentication failure.

The other failed logon was an interactive-type event for which the target account and precise cause could not be established from the examined fields.

A significant computer-name discrepancy was also identified: 154 records contain the name HOST_B, while 12,108 contain HOST_A.

No conclusion of malicious activity or evidence tampering is justified by the findings alone.

Further attribution would require verification of the evidence source and examination of additional endpoint records.

## 9. Final Assessment

**Investigation status:** Initial examination completed.

**Outstanding limitation:** Source-system discrepancy unresolved.

**Evidence integrity:** Acquired file and working copy hashes matched.

**Overall conclusion:** Authentication-related activity was identified and documented. The available evidence is insufficient to establish malicious activity or conclusively attribute all records to one computer.

