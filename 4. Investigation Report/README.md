# Wazuh SOC Home Lab: Investigation Report

## Report purpose and scope

This report brings together the Windows and Linux endpoint monitoring, account-activity review, File Integrity Monitoring (FIM), custom detection-rule testing, SSH authentication monitoring, and Active Response exercises documented in this repository.

**Important scope note:** The activity described here was generated deliberately as controlled testing in my own VMware-based home lab. This is an investigation of simulated security-relevant events and the detections/response tested against them. It is not evidence that an external attacker compromised the environment, and the separate exercises should not be treated as one confirmed real-world incident.

## Findings

1. **Windows account activity was generated and recorded.** The lab included enabling the built-in Guest account (Windows Security Event ID 4722), creating a temporary test account (Event ID 4720), adding a test account to the local Administrators group (Event ID 4732), and deleting the temporary account (Event ID 4726). The events were reviewed in Wazuh.
2. **File changes and deletion were detected on both endpoints.** A dummy file in a Windows payroll test folder was modified and deleted. A separate dummy file in a directory created for the Ubuntu test was also modified and deleted. Wazuh displayed the corresponding FIM events, including integrity-checksum changes and deletion activity.
3. **A custom Guest-account detection rule was created and tested.** The rule was intended to detect the Windows Guest account being enabled. The rule was tested against the relevant activity. The exact rule ID and XML are not recorded in the notes.
4. **Repeated SSH authentication failures were observed in the controlled test.** Failed SSH attempts against the Ubuntu endpoint were visible in Wazuh. The detection was refined to identify multiple attempts rather than relying on an ambiguous single failure.
5. **Active Response blocked the source IP during the test.** The configured response was checked, the block was observed, and the failed attempts and block evidence were reviewed together. The exact source IP, response command, threshold, and response timeout are not recorded in the report notes.
6. **Connectivity was restored after the response test.** The connection was re-enabled and a subsequent ping succeeded.
7. **The available evidence does not establish a successful unauthorised login or compromise.** The SSH exercise documents failed attempts and a separate successful lab-user SSH session in the broader telemetry exploration. The notes do not establish that the successful session resulted from the failed attempts or that any account was compromised.

## Investigation summary

The lab was used to generate controlled endpoint and authentication activity and observe how Wazuh collected, displayed, detected, and responded to it.

On Windows, account-management actions were performed for testing. The Guest account was enabled to validate a custom detection rule. A temporary test account was created, added to the local Administrators group during the exercise, and later deleted. These actions provided examples of account creation, enablement, group membership change, and deletion events for review.

FIM was then tested on Windows and Ubuntu using dummy data. After the monitored files were modified, Wazuh showed integrity-checksum changes. After the files were deleted, Wazuh showed deletion events. These were deliberate file operations for validating monitoring, not evidence of malicious file tampering.

Separately, repeated failed SSH login attempts were generated against the Ubuntu endpoint. The initial detection was refined to identify multiple attempts. Wazuh Active Response was configured and tested to block the source IP associated with the activity. The block was verified, the connection was subsequently re-enabled, and a successful ping confirmed that connectivity had returned.

Taken together, the exercises demonstrate collection, event review, detection-rule validation, file-change monitoring, automated response, and recovery checks. They do not establish a single attack chain or a confirmed security incident.

## Who, What, When, Where, Why, and How

### Who

- **Activity source:** The lab operator generated the Windows account actions, dummy-file changes/deletions, and SSH authentication attempts as controlled tests.
- **Windows accounts involved:** The built-in Guest account was enabled during the test. A temporary test account was created, added to the local Administrators group, and deleted. Repository notes and screenshot names refer to the temporary account as user1.
- **SSH identities:** The SSH test included attempts using an invalid username and incorrect credentials. A separate successful SSH login for the lab user pbareki is documented in the repository's earlier telemetry exercise. The available notes do not establish that this successful login was connected to the failed-attempt sequence.
- **Attribution limitation:** No external person or attacker was identified. The activity was generated by the lab operator.

### What

- Windows local-account activity was generated and reviewed, including Guest account enablement, test-account creation, local Administrators group membership, and test-account deletion.
- Dummy files were modified and deleted on Windows and Ubuntu. Wazuh FIM recorded checksum changes and deletion events.
- Repeated failed SSH authentication attempts were generated against the Ubuntu endpoint.
- A refined detection rule identified multiple failed attempts, and Active Response blocked the associated source IP during the test.
- The connection was re-enabled and connectivity was checked with a successful ping.

### When

The repository records the order of the exercises but does not provide reliable event timestamps or the dates on which each action occurred. Exact start/end times, duration, and timezone therefore cannot be stated from the available evidence.

The exercises were completed as separate stages of the home-lab project. The evidence confirms that the tests occurred, but it does not establish whether any of the activity is continuing now.

**Timezone:** Not recorded. No timestamps have been converted or inferred.

### Where

The lab ran on VMware Workstation Pro 25.0.0.24995812 using a private NAT network.

| Host / component | Role in the exercise | Recorded details |
|---|---|---|
| Windows 11 endpoint | Windows account activity, Security events, and Windows FIM tests | Latest recorded address: 192.168.149.130 |
| Ubuntu Server 24.04 endpoint | Linux authentication telemetry, SSH tests, and Ubuntu FIM tests | An earlier address note lists 192.168.149.132; it may have changed |
| Wazuh 4.14.9 server stack | Agent telemetry collection, event review, detection, dashboard, and Active Response | An earlier address note lists 192.168.149.133; confirm the current address before relying on it |

The Windows address is the latest one recorded in the repository. The Ubuntu and Wazuh addresses are historical notes, not verified current addresses. All three virtual machines were part of the lab environment; the exact placement of the Wazuh manager, indexer, and dashboard should be confirmed from the running environment if needed.

### Why

The activity was performed to validate monitoring and response capabilities in a controlled learning environment. The purpose was to understand how account changes, file modifications/deletions, and repeated SSH authentication failures appear in Wazuh, and to test whether a custom rule and Active Response workflow behave as expected.

No motive for an external actor is applicable or established because these were simulated tests. The report does not infer malicious intent from a checksum change or a failed login by itself.

### How

- Windows account actions were generated on the Windows 11 endpoint and reviewed using Windows Security telemetry in Wazuh.
- The Guest-account scenario was used to create and test a custom Wazuh detection rule.
- Windows and Ubuntu test files/directories were added to FIM monitoring. The files were modified and deleted to generate observable integrity events.
- SSH failures were generated against the Ubuntu endpoint. Wazuh logs were reviewed and the detection was refined to identify multiple attempts.
- An Active Response configuration was tested against the refined detection. The source IP was blocked, the block was verified, and connectivity was later restored and tested with ping.

## Was a file deleted?

**Yes, in both controlled FIM exercises.** The Windows dummy payroll test file was deleted, and Wazuh displayed a deletion event. The Ubuntu dummy test file was also deleted, and Wazuh displayed the corresponding file event.

These were test files created for the exercise. The available notes do not indicate that a production file or user data was deleted.

## Was SSH abuse observed?

**Repeated failed SSH authentication attempts were observed during the controlled simulation.** The attempts were generated deliberately against the Ubuntu SSH endpoint. The detection was refined to identify multiple attempts, and Active Response blocked the associated source IP.

This demonstrates how repeated authentication failures can be investigated and handled in the lab. It should not be described as an actual external brute-force attack. The exact source IP, number of attempts, timestamps, and threshold are not available in the written notes and are therefore not asserted here.

## Recommendations

The following recommendations are based on the behaviours tested and are intended as practical improvements for the lab. They are also broadly relevant to a comparable small environment.

1. **Keep unnecessary accounts disabled.** Leave the Windows Guest account disabled unless there is a documented requirement to enable it. Review local accounts regularly and remove temporary test accounts after exercises.
2. **Review privileged group membership.** Monitor additions to the local Administrators group and verify that every membership change is authorised and documented.
3. **Retain and review account-management telemetry.** Continue collecting Windows Security events for account creation, enablement, group membership changes, account changes, and deletion. Correlate the actor (subject) with the affected account (target).
4. **Maintain FIM coverage for important paths.** Monitor sensitive directories and configuration locations on Windows and Linux. Establish a known baseline, investigate unexpected checksum changes, and validate whether changes were authorised before classifying them as malicious.
5. **Harden SSH access.** Use strong authentication, restrict SSH access to required users and trusted network sources where practical, keep the SSH service and operating system updated, and avoid exposing the lab SSH service beyond the intended network.
6. **Monitor repeated authentication failures.** Keep the refined detection under test, tune its conditions to reduce false positives, and review the source address, attempted username, target host, and surrounding authentication events before taking action.
7. **Use Active Response cautiously.** Confirm that the detection is sufficiently specific before enabling automatic blocking. Define an appropriate response duration, exclusions for trusted management systems, logging, and a tested recovery procedure. A broad or incorrect rule can block legitimate administrators.
8. **Verify recovery after response actions.** Continue checking that a block has taken effect and that the intended connection can be restored safely after the test.
9. **Improve investigation recordkeeping.** Record event timestamps with timezone, agent/host name, source and destination addresses, account names/SIDs, rule IDs, relevant event IDs, response action, and the outcome of recovery tests. Capture the exact threshold and response settings when documenting future rule changes.
10. **Synchronise system time.** Ensure the Windows, Ubuntu, and Wazuh systems use reliable time synchronisation so events can be correlated accurately across hosts.

## Evidence and supporting lab documentation

This report is based on the exercises and evidence documented in the following repository sections:

- [Main lab documentation: deployment, telemetry, Windows account events, SSH exploration, and dashboards](../README.md)
- [File Integrity Monitoring and Guest-account detection rule](../2.%20File%20Integrity%20Monitorng/README.md)
- [Active Response: repeated SSH failures, IP block, and connectivity restoration](../3.%20Active%20Response/README.md)

The linked documentation contains the supporting screenshots for the account events, FIM modifications/deletions, SSH failures, refined detection, Active Response block, and recovery check.

## Investigation limitations

- Exact event timestamps, dates, timezone, duration, and whether activity is ongoing were not preserved in the written notes.
- The exact source IP for the SSH attempts, number of failures, rule IDs, rule thresholds, response command, and response timeout are not specified.
- The Ubuntu and Wazuh IP addresses are historical notes and may have changed under VMware NAT.
- The exact Linux FIM directory path is not recorded.
- The available evidence documents controlled test actions. It does not establish external attribution, unauthorised access, data exfiltration, persistence, or compromise.
- The successful SSH login for the lab user appears in the broader telemetry exercise, but there is insufficient evidence to connect it to the separate failed-login/Active Response test.

## Conclusion

The investigation exercise successfully brought together the main stages developed throughout this Wazuh home lab: endpoint telemetry collection, Windows account-event review, FIM on Windows and Ubuntu, custom detection-rule testing, repeated SSH failure detection, Active Response, and connectivity recovery verification.

The strongest conclusion supported by the evidence is that Wazuh collected and displayed the controlled test activity, the configured detections were exercised, and the Active Response workflow blocked the source IP before connectivity was restored. The tests provide a foundation for further SOC investigation practice. They should remain clearly labelled as simulations rather than a confirmed compromise.
