# Evidence Acquisition Record

## Case Information
- **Case ID:** DFIR-001
- **Evidence ID:** DFIR-001-E01
- **Investigator:** Analyst
- **Evidence description:** Windows Security event log
- **Source system:** HOST_A
- **Operating system:** Windows 10

## 1. Evidence Source
- **Original source:** Windows Security event log
- **Export method:** Event Viewer — Save All Events As
- **Export format:** EVTX
- **Original export filename:** Security.evtx
- **Original export location:** `C:\Users\analyst\Documents\DRIR-001\Security.evtx`

## 2. Acquisition and Transfer
- **Export date:** 2026-12-05
- **Transfer method:** SCP over SSH
- **Transfer source:** Windows 10 virtual machine
- **Transfer destination:** Kali investigation system
- **Evidence filename on Kali:** `Security.evtx`

## 3. Evidence Verification
- **Hash algorithm:** SHA-256
- **Windows source hash:** `561DEBB472FD24988ED4D431ED50EBBA49D8808804737F643D3C4D3CDB7DCD76`
- **Kali received-file hash:** `561debb472fd24988ed4d431ed50ebba49d8808804737f643d3c4d3cdb7dcd76`
- **Result:** Matching hashes

## 4. Evidence Preservation
- **Evidence original:** `evidence/Security.evtx`
- **Working copy:** `working/Security-working.evtx`
- **Working-copy hash:** `561debb472fd24988ed4d431ed50ebba49d8808804737f643d3c4d3cdb7dcd76`
- **File permissions on evidence original:** Read-only for all users (`0444`)

## 5. Notes and Limitations
- The original Windows Security log was exported using Event Viewer.
- SHA-256 hashes matched between the Windows export and the Kali copy.
- A working copy was created for examination.
- The read-only permission is a basic precaution, not a guarantee of immutable storage.
- Hash agreement verifies matching file contents; it does not independently prove the source log's completeness or authenticity.
