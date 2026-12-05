# Project 06 — Windows Endpoint Investigation

## Overview

This project documents a practical Digital Forensics and Incident Response (DFIR) investigation of Windows Security event logs.

The investigation was performed in a controlled Windows 10 virtual machine environment, using Kali Linux as the forensic examination workstation.

The project demonstrates the process of acquiring, preserving, examining and analysing Windows EVTX evidence, documenting findings and producing an investigation report.

## Investigation objectives

- Acquire a Windows Security event log.
- Transfer the evidence securely to the investigation workstation.
- Calculate and verify SHA-256 hashes.
- Preserve the original evidence and conduct examination using a working copy.
- Parse EVTX records using libevtx.
- Examine successful and failed authentication events.
- Identify source-system inconsistencies.
- Document findings, limitations and conclusions.
- Produce a reproducible learning exercise.

## Tools

- Windows Event Viewer
- Windows 10
- Kali Linux
- Oracle VirtualBox
- OpenSSH and SCP
- libevtx / evtxexport
- SHA-256 utilities
- GNU grep
- file
- stat
- Mousepad

## Project structure

- `acquisition/` — evidence acquisition procedure
- `evidence/` — description of the training evidence; no private original evidence
- `practice-dataset/` — sanitised learning dataset
- `analysis/` — investigation observations and analysis
- `screenshots/` — reviewed and redacted screenshots
- `reports/` — investigation report
- `hashes/` — hashes for published project files
- `learning-notes/` — commands, explanations and lessons learned

## Important evidence notice

This is a controlled training investigation, not a real corporate incident investigation.

Publicly distributed material is sanitised for educational use. Original EVTX files and unredacted working files are retained separately and are not included in this public repository.

The sanitised dataset is intended for learning and should not be treated as original forensic evidence.

## Learning outcomes

After completing this exercise, learners should be able to:

1. Explain the basic acquisition and preservation of Windows event logs.
2. Identify the purpose of SHA-256 hashing.
3. Convert EVTX files into XML using libevtx.
4. Search Windows event records.
5. Interpret basic authentication event fields.
6. Recognise limitations in event-log attribution.
7. Document findings in a structured forensic report.

## Investigation status

Initial examination and report preparation completed.

The source-system discrepancy remains unresolved and is documented as an evidence limitation.
