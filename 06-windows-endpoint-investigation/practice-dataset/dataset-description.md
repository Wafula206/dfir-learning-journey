# Authentication Events — Practice Dataset

## Dataset origin

This dataset is a sanitised educational derivative of two Event ID 4625 records examined during the DFIR-001 Windows endpoint investigation.

Personal account names and computer names have been replaced with aliases.

The event IDs, timestamps, logon types and authentication status codes have been retained from the examined records.

## Dataset contents

The dataset contains two failed authentication events:

- Record 4907: Failed interactive-type logon. The target account was not recorded in the available fields.
- Record 7716: Failed network logon targeting the disabled Guest account.

## Field descriptions

| Field | Description |
|---|---|
| EventRecordID | Windows event record identifier |
| EventID | Windows Security event identifier |
| Timestamp_EAT | Event timestamp in East Africa Time |
| Computer | Anonymised computer name |
| SubjectUserName | Account associated with the logon request |
| TargetUserName | Account targeted by the request |
| LogonType | Type of logon operation |
| Status | Windows authentication status |
| SubStatus | More specific authentication status |
| Interpretation | Initial investigative interpretation |

## Practice exercises

1. Identify the two failed authentication events.
2. Explain the difference between Logon Type 2 and Logon Type 3.
3. Identify which event targeted the Guest account.
4. Explain what the status and substatus codes indicate.
5. Explain why a failed logon does not automatically establish malicious activity.
6. Identify what additional evidence would help investigate each event.

## Limitations

This dataset contains only two failed-logon records. It is not a complete Security event log and cannot reproduce every part of the original investigation.

It is provided for educational analysis and should not be represented as original forensic evidence.

The anonymised aliases are used to protect personal and system identifiers.
