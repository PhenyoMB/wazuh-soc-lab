# File Integrity Monitoring and Custom Detection Rule

This stage of my Wazuh SOC home lab focused on three practical tasks:

1. Setting up File Integrity Monitoring (FIM) on my Windows endpoint.
2. Repeating the FIM proof of concept on my Ubuntu endpoint.
3. Creating and testing a custom detection rule for when the Windows Guest account is enabled, using AI as an aid during rule creation.

These were controlled tests using dummy files and account activity in my own lab environment.

## Lab context

- Wazuh: 4.14.9
- Windows endpoint: Windows 11
- Linux endpoint: Ubuntu Server 24.04
- Hypervisor: VMware Workstation Pro 25.0.0.24995812
- Network mode: VMware NAT
- Latest recorded Windows endpoint IP: `192.168.149.130`
- Previous Windows endpoint IP: `192.168.149.134`

The Windows endpoint's IP address changed from `192.168.149.134` to `192.168.149.130`. Since the VMs use VMware NAT networking, the address can change. The latest address recorded for the Windows endpoint is `192.168.149.130`; check the current address in the VM rather than relying on an older note.

## 1. Windows File Integrity Monitoring

### Objective

Create a dummy file and configure Wazuh to monitor it for changes.

### Steps and observations

1. Created a dummy file named `DummyData` in a local-disk folder called `payroll`.
2. Changed the FIM settings so Wazuh would monitor the test file/directory.
3. Restarted the Wazuh service after making the changes to the `ossec` configuration file.
4. Checked the Wazuh dashboard. The FIM event list was initially empty, as expected before making a change.
5. Modified the test file and checked the dashboard. The change appeared in the events.
6. Deleted the test file and confirmed that a deletion event appeared as well.

An **integrity checksum change** indicates that the file's recorded hash changed. It provides evidence that the monitored file changed; it does not, on its own, tell us whether the change was expected or malicious.

### Screenshots

![A dummy payroll file was created on the Windows endpoint for the FIM test.](Images/1.%20Payroll%201.png)

*Creating the test payroll file.*

![Additional view of the payroll test file.](Images/Payroll%202.png)

*The dummy data used for the test.*

![The FIM settings were changed to monitor the DummyData file.](Images/1.%20Settinng%20Up%20FIM%20to%20monitor%20the%20DummyData%20file.png)

*Configuring FIM to monitor the test data.*

![The FIM event list was initially empty.](Images/1.%20FIM%20Logs%20Initially%20Empty%20As%20Expected.png)

*Initial dashboard check before modifying the file.*

![Wazuh recorded the change to the monitored file.](Images/2.%20The%20Change%20Shows%20Up%20In%20The%20Events.png)

*The file change appears in the Wazuh events.*

![Wazuh recorded the deletion of the monitored file.](Images/3.%20Deleted%20File%20And%20Event%20Shows%20Up%20As%20Well.png)

*The deletion event appears in the dashboard.*

## 2. Ubuntu File Integrity Monitoring

### Objective

Set up FIM on Ubuntu and check whether Wazuh records changes to a test file.

### Steps and observations

1. Switched to the root user.
2. Created a dummy-data directory and a file to monitor.
3. Added the directory to the FIM settings.
4. Checked the dashboard before changing the file. No events had been recorded at that point.
5. Modified the file.
6. Checked Wazuh and observed an integrity checksum change.
7. Deleted the file and observed the corresponding file event.

The exact directory path used for this test is not included in my notes, so it is not specified here.

### Screenshots

![Root access and creation of the Ubuntu dummy directory and file.](Images/1.%20Switch%20The%20Root%20User%20And%20Created%20The%20Dummy-Data%20%2B%20File%20Which%20We%20Will%20Be%20Monitoring.png)

*Switching to root and creating the dummy data and file.*

![The Linux test directory was added to FIM settings.](Images/2.%20Adding%20The%20Directory%20To%20My%20FIM.png)

*Adding the directory to FIM.*

![The initial Linux FIM event view was empty.](Images/3.%20Proof%20Of%20Concept%20No%20Events%20Recorded.png)

*Checking for events before modifying the file.*

![The Linux test file was modified.](Images/4.%20Modifying%20File.png)

*Modifying the test file.*

![Wazuh recorded a checksum change on the Linux endpoint.](Images/5.%20Integrity%20Checksum%20Changed%20Similar%20To%20Windows.png)

*The checksum change is recorded in Wazuh.*

![Wazuh recorded checksum-change and file-deletion activity on Linux.](Images/7.%20Integrity%20Checksum%20Changed%20%2B%20File%20Deleted.png)

*The events show the file change and deletion.*

## 3. Custom Windows detection rule: Guest account enabled

### Objective

Create a custom Wazuh detection rule for the Windows Guest account being enabled, then test whether the rule works as intended. AI was used to help with creating the rule.

### Steps and observations

1. Created a custom rule for the Guest account enabled scenario.
2. Reviewed the rule in the Wazuh interface.
3. Tested the rule to check that it functioned as intended.

The important lesson from this exercise is to **always test a custom rule after creating it**. A rule should not be considered successful just because it has been written or saved. Generate the relevant test activity and check whether the expected detection appears.

### Understanding rule levels

Wazuh rule levels represent severity. The level is one part of how an alert is prioritised. The rule's description and the information it provides should also make it clear what activity was detected. A higher severity level does not automatically make a rule more informative or more accurate.

The exact rule XML and rule ID are not included in my notes, so they are not reproduced here.

### Screenshots

![The custom rule for enabling the Windows Guest account was created.](Images/1.%20Created%20Rule%20For%20Guest%20Account%20Enabled.png)

*Creating the Guest-account-enabled detection rule.*

![The created Guest-account rule is shown in Wazuh.](Images/2.%20Here%20Is%20Our%20Created%20Rule.png)

*Reviewing the custom rule.*

## 4. SSH host-key warning encountered

While connecting to the Ubuntu VM over SSH, I encountered a warning that the server's host key did not match the key previously saved by my Windows machine.

The warning identified an offending ECDSA key in:

```text
C:\Users\Weebpotato\.ssh\known_hosts
```

It also identified line 6 and the server address `192.168.149.129`.

### What the warning means

SSH stores the identity of a server in the local `known_hosts` file. When connecting again, the SSH client checks that the server presents the same host key. If the key differs, SSH warns that the server identity has changed.

In a virtual-machine lab, possible explanations include:

- The IP address was previously used by a different VM.
- The server was rebuilt or its operating system reinstalled.
- The server's SSH host keys were regenerated.

An IP address being reused by another VM is a plausible explanation in a NAT lab, but the warning alone does not prove why the key changed. It is a security check and should not simply be ignored.

### Safe way to resolve it

Before accepting a replacement key, verify the new server fingerprint through a trusted channel, such as the VM's console. If the fingerprint matches the server you intended to reach, remove the stale entry for that IP from the Windows SSH known-hosts file:

```powershell
ssh-keygen -R 192.168.149.129
```

Then reconnect:

```powershell
ssh pbareki@192.168.149.129
```

SSH will ask whether to trust the new host key. Accept it only after verifying that the fingerprint belongs to the intended VM. Do not remove the warning or accept a new key if the server identity has not been confirmed.

## 5. Key takeaways

- FIM can be used to monitor files on both Windows and Linux endpoints.
- Establishing a baseline before changing a file makes it easier to identify the events generated by the test.
- A checksum change indicates that the monitored file's recorded hash changed.
- Wazuh recorded events for both file modification and deletion in the Windows and Ubuntu tests.
- Restart the Wazuh service after changing the configuration file, as done during this lab exercise.
- AI can assist with drafting a custom rule, but the rule still needs to be tested against the intended activity.
- Rule severity and rule description serve different purposes. Severity helps prioritise an alert, while a clear description helps explain what was detected.
- SSH host-key warnings protect against connecting to an unexpected server. Verify a changed fingerprint before trusting it.

## 6. Next stage

The next planned activities are to explore Wazuh Active Response and carry out a practical security investigation, documenting the activity, relevant alerts and events, evidence, findings, and response.

## References

- [Wazuh documentation: File Integrity Monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html)
- [Wazuh documentation: Syscheck configuration reference](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/syscheck.html)
- [Wazuh documentation: Rules syntax](https://documentation.wazuh.com/current/user-manual/ruleset/ruleset-xml-syntax/rules.html)
- [Microsoft Learn: Event 4722 - A user account was enabled](https://learn.microsoft.com/windows/security/threat-protection/auditing/event-4722)
- [OpenSSH: ssh-keygen manual](https://man.openbsd.org/ssh-keygen)
