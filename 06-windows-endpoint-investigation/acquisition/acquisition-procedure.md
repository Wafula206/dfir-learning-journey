# Windows Security Log Acquisition Procedure

## 1. Purpose

This procedure describes how Windows Security event logs were acquired in a controlled digital forensics training environment.

The objective is to preserve the source evidence, document the acquisition process, transfer the exported file securely and verify its integrity.

## 2. Laboratory Environment

- Evidence source: Windows 10 virtual machine
- Investigation workstation: Kali Linux
- Virtualisation platform: Oracle VirtualBox
- Evidence format: Windows EVTX
- Evidence channel: Windows Security
- Transfer method: OpenSSH / SCP
- Hash algorithm: SHA-256

Machine names, usernames, network addresses and local file paths have been anonymised in this public document.

## 3. Acquisition Procedure

### Step 1 — Identify the evidence source

Identify the Windows computer and the Security event log to be acquired.

Record the source computer, operating system, date and time, time zone, event channel and investigator.

### Step 2 — Export the Security event log

On Windows:

1. Open Event Viewer.
2. Navigate to Windows Logs.
3. Select Security.
4. Right-click Security.
5. Select Save All Events As.
6. Save the log in EVTX format.
7. Record the export location and file details.

Do not modify the original event log during examination.

### Step 3 — Calculate the source hash

Calculate a SHA-256 hash of the exported EVTX file on the source system.

Record the hash and the method used.

### Step 4 — Transfer the evidence

Transfer the exported EVTX file to the Kali investigation workstation using SCP over the authorised laboratory network.

Document the transfer method, source, destination and date.

### Step 5 — Verify evidence integrity

Calculate the SHA-256 hash of the transferred file on Kali.

Compare it with the source-system hash.

Matching hashes establish that the compared files have identical contents.

### Step 6 — Preserve the acquired evidence

Retain the acquired file separately from analysis outputs.

Apply appropriate access restrictions and avoid modifying the acquired copy.

A read-only file permission is a basic precaution; it is not equivalent to hardware write protection or an immutable evidence store.

### Step 7 — Create a working copy

Create a separate working copy for examination.

Calculate its SHA-256 hash and compare it with the acquired evidence hash.

### Step 8 — Parse the EVTX file

Use libevtx `evtxexport` to convert the working copy into XML for examination.

Retain the original EVTX and the converted XML separately.

## 4. Evidence Integrity Considerations

Hash verification provides a means of detecting changes between compared files.

It does not independently prove:

- The completeness of the original event log.
- The authenticity of the source system.
- The accuracy of the system clock.
- The absence of prior modification.
- The identity of the person who generated an event.

## 5. Public Portfolio Notice

This procedure is a sanitised educational description of a laboratory exercise. Original evidence files, private paths, account identifiers and unredacted acquisition details are not included in this public project.
