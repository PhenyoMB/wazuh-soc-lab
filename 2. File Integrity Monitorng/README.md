# File Integrity Monitoring and Custom Detection Rule

This stage extends the Wazuh SOC home lab beyond initial deployment and dashboard exploration. It covers two practical exercises:

1. Configure File Integrity Monitoring (FIM) on the Windows and Ubuntu endpoints and verify that file changes are recorded.
2. Create and test a custom Windows detection rule for enabling the built-in Guest account.

The tests use dummy files and controlled account activity inside the isolated lab. They are not production monitoring or a full incident investigation.

## Lab context

- Wazuh: 4.14.9
- Windows endpoint: Windows 11
- Linux endpoint: Ubuntu Server 24.04
- Hypervisor: VMware Workstation Pro 25.0.0.24995812
- Network mode: VMware NAT was used in the lab.
- Windows endpoint IP recorded in the latest notes: `192.168.149.130`

The Windows endpoint address changed from the earlier recorded `192.168.149.134`. The notes attribute this to the VMware NAT network assigning a different DHCP lease. Treat these addresses as lab observations, not permanent identifiers. Confirm current addresses and agent connectivity after a VM restart or VMware network-service change. The current Ubuntu and Wazuh server addresses were not included in this update, so they are intentionally not repeated here.

## 1. Windows File Integrity Monitoring

### Objective

Monitor a test directory and file on the Windows endpoint, then confirm that Wazuh records file modifications and deletion.

### Procedure

1. Create a dummy test file named `payroll` in the Windows endpoint's local disk. The screenshots also refer to the test data as `DummyData`.
2. Open the Wazuh agent configuration file, `ossec.conf`, with administrative privileges.
3. In the `<syscheck>` configuration, add the test directory to be monitored with real-time monitoring enabled.
4. Save the configuration.
5. Restart the **Wazuh agent service** on the Windows endpoint so the configuration change takes effect.
6. Check the agent's File Integrity Monitoring view in the Wazuh dashboard. An initially empty event list is expected before a monitored change is made.
7. Modify and save the test file, then review the resulting FIM event.
8. Delete the test file and verify that a deletion event is recorded.

### Observed result

- The initial FIM event view was empty before the test change.
- After modifying the file, Wazuh recorded an integrity checksum change. This indicates that the file's recorded content hash changed.
- After deleting the file, Wazuh recorded a file-deletion event.

A checksum-change event is evidence that monitored file content or attributes changed; it does not, by itself, establish whether the change was malicious. An analyst still needs to identify the file, user/context, timestamp, and whether the change was expected.

### Screenshots

![A dummy payroll file was created on the Windows endpoint for the FIM test.](Images/1.%20Payroll%201.png)

*Creating the test payroll file on Windows.*

![Additional view of the payroll test file.](Images/Payroll%202.png)

*The test file used to generate controlled changes.*

![The Windows FIM configuration was updated to monitor the test directory.](Images/1.%20Settinng%20Up%20FIM%20to%20monitor%20the%20DummyData%20file.png)

*Adding the test directory to the Windows agent's FIM configuration.*

![The FIM event list was empty before a test modification was made.](Images/1.%20FIM%20Logs%20Initially%20Empty%20As%20Expected.png)

*Baseline check: no FIM events had been generated yet.*

![Wazuh recorded a checksum change after the monitored file was modified.](Images/2.%20The%20Change%20Shows%20Up%20In%20The%20Events.png)

*The file modification appears in Wazuh as an integrity checksum change.*

![Wazuh recorded the monitored file deletion.](Images/3.%20Deleted%20File%20And%20Event%20Shows%20Up%20As%20Well.png)

*The file deletion is also visible in the FIM events.*

## 2. Ubuntu File Integrity Monitoring

### Objective

Repeat the FIM proof of concept on the Ubuntu endpoint to verify that file changes and deletion are detected on Linux as well.

### Procedure

1. Switch to the root account for the configuration and test-file creation steps.
2. Create a dummy directory and test file on Ubuntu.
3. Add the directory to the Ubuntu agent's `<syscheck>` configuration in `/var/ossec/etc/ossec.conf`, with real-time monitoring enabled.
4. Save the configuration and restart the **Wazuh agent service on Ubuntu**.
5. Check the Linux agent's FIM events before changing the test file. The initial absence of events provides a baseline.
6. Modify the test file and review the new FIM event.
7. Delete the test file and confirm that the deletion event is recorded.

The walkthrough used `/opt/company-data` as an example directory. Confirm the exact path configured on the lab endpoint before treating that example as the actual monitored path.

### Observed result

- No events were present in the initial proof-of-concept check.
- After the file was modified, Wazuh recorded an integrity checksum change.
- After the file was deleted, Wazuh recorded the corresponding deletion event.

### Screenshots

![Root access and creation of the Ubuntu dummy directory and file.](Images/1.%20Switch%20The%20Root%20User%20And%20Created%20The%20Dummy-Data%20%2B%20File%20Which%20We%20Will%20Be%20Monitoring.png)

*Creating the Linux test directory and file.*

![The Linux test directory was added to FIM configuration.](Images/2.%20Adding%20The%20Directory%20To%20My%20FIM.png)

*Adding the Ubuntu directory to the agent's FIM configuration.*

![The initial Linux FIM event view was empty.](Images/3.%20Proof%20Of%20Concept%20No%20Events%20Recorded.png)

*Baseline check before modifying the test file.*

![The Linux test file was modified.](Images/4.%20Modifying%20File.png)

*Generating a controlled file modification on Ubuntu.*

![Wazuh recorded a checksum change on the Linux endpoint.](Images/5.%20Integrity%20Checksum%20Changed%20Similar%20To%20Windows.png)

*Ubuntu FIM detected the file change.*

![Wazuh recorded file modification and deletion activity on Linux.](Images/7.%20Integrity%20Checksum%20Changed%20%2B%20File%20Deleted.png)

*Linux FIM events showing the checksum change and file deletion.*

## 3. Custom Windows detection rule: Guest account enabled

### Objective

Create a custom Wazuh rule that identifies the Windows built-in Guest account being enabled, rather than relying only on a broader built-in account-management alert.

The Windows Security event used for the account-enable action is **Event ID 4722** (a user account was enabled).

### Test and rule-development process

1. Confirm the Guest account was disabled before the test.
2. Use the Wazuh archives / Discover view to inspect the event generated when the account is enabled.
3. Narrow the search using the Guest target account and Event ID 4722, rather than relying only on a broad search term.
4. Review the decoded event fields and the existing Wazuh rule that handles Windows account-management activity.
5. Draft a custom rule in `local_rules.xml`. AI was used as an aid to draft and troubleshoot the rule, with the Wazuh rule syntax documentation and existing built-in rules used as references.
6. Save and reload the rules through the Wazuh dashboard.
7. Disable and re-enable the Guest account to generate a fresh test event.
8. Check the resulting alert and confirm that the custom rule description is present.

### Troubleshooting and validation

The first version of the custom rule did not trigger as intended. The investigation exposed a field-name mismatch: the initial query/rule draft used a `data.win...` field path, while the decoded event and the existing Wazuh rule used the `win.system.eventid` field.

The rule was then adjusted to align with the event's decoded field and the relevant built-in rule grouping/parent conditions. A subsequent controlled disable-and-enable test produced the expected custom rule description in Wazuh.

This was an important validation step: an AI-generated rule is only a starting point. Its field names, conditions, grouping, parent-rule relationship, syntax, and actual behaviour must be checked against the event data and tested. A rule that saves successfully is not necessarily a rule that detects the intended activity.

**Rule severity:** Wazuh rule levels range from 0 to 16. The walkthrough discusses level 12 for the custom rule. Rule level should reflect the significance of the activity and the environment's alerting requirements; it is not a substitute for testing or context.

> **Implementation note:** This write-up documents the observed rule-development and test process. The exact final XML, custom rule ID, and parent rule ID are not reproduced here because the final saved `local_rules.xml` content was not supplied as text. Use the rule screenshot and the live configuration as the source of truth for those exact values.

### Screenshots

![The Windows Guest account was disabled before the controlled test.](../images/17.%20Guest%20account%20disabled%20by%20default.png)

*Baseline state: Guest account disabled before testing.*

![The Wazuh custom rule for enabling the Guest account was created.](Images/1.%20Created%20Rule%20For%20Guest%20Account%20Enabled.png)

*Creating the custom Guest-account-enabled rule.*

![The custom rule configuration is shown in the Wazuh dashboard.](Images/2.%20Here%20Is%20Our%20Created%20Rule.png)

*Reviewing the custom rule configuration.*

## 4. Configuration issue encountered

An additional error was captured during the FIM configuration exercise. The screenshot is retained as evidence of the issue encountered, but the exact error message and resolution have not been transcribed into the notes. It is therefore not attributed to a specific cause here.

![An error encountered during the FIM configuration exercise.](Images/Last.%20Interesting%20Error.png)

*An error was encountered during setup. The exact message and resolution should be added after reviewing the screenshot and confirming the fix.*

## 5. Key takeaways

- **FIM needs a defined scope.** Select the directories and files that matter, then configure real-time monitoring where immediate change visibility is required.
- **Restart the correct service after configuration changes.** Restart the Wazuh agent on the endpoint whose `ossec.conf` was changed. Reloading manager rules is a separate operation.
- **Establish a baseline.** An initially empty event view helped distinguish the test-generated changes from earlier activity.
- **A checksum change is a signal, not a verdict.** It shows that monitored file content/hash changed; context is needed to decide whether the activity is expected or suspicious.
- **Use the event's decoded fields.** The custom rule troubleshooting showed why matching the actual decoder field matters.
- **AI-assisted rule writing requires verification.** Compare suggested rules with Wazuh's rule syntax and existing rules, then test both the intended trigger and cases that should not trigger.
- **Use stable host identification where possible.** NAT DHCP address changes can make old IP-based notes stale. Re-check endpoint addresses and agent status when connectivity changes.

## 6. Next stage

The next planned lab activity is **Active Response**. After that, the lab will be extended with a practical security investigation that documents a scenario, alert triage, evidence, timeline, findings, and recommended response.

## References

- [Wazuh documentation: File Integrity Monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)
- [Wazuh documentation: Syscheck configuration reference](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/syscheck.html)
- [Wazuh documentation: Rules syntax](https://documentation.wazuh.com/current/user-manual/ruleset/ruleset-xml-syntax/rules.html)
- [Wazuh documentation: Ruleset test / log test](https://documentation.wazuh.com/current/user-manual/ruleset/testing.html)
- [Microsoft Learn: Audit User Account Management](https://learn.microsoft.com/windows/security/threat-protection/auditing/audit-user-account-management)
- [Microsoft Learn: Event 4722 - A user account was enabled](https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4722)
