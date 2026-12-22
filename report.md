<img width="977" height="732" alt="image" src="https://github.com/user-attachments/assets/c077415b-8fce-4845-9129-8b45979c1f07" />

Attacks and security tests in our project


1. Service discovery and initial access

Identify exposed services, applications, software versions and potential entry points. Determine whether a discovered vulnerability could provide an initial foothold.
Discovery first
ATT&CK: T1046, T1190 where applicable




2. Credential exposure and misuse

Check whether configuration files, scripts or other accessible resources expose test credentials. Verify whether those credentials provide access to another lab service.
Credential testing
ATT&CK: T1552, T1078 where applicable




3. Local system and permission discovery

Investigate users, groups, running processes, service accounts, directories, permissions and accessible files. Identify relationships that may enable further access.
Component discovery
ATT&CK: T1083, T1007 where applicable




4. Privilege escalation

Identify whether weak permissions, vulnerable software, unsafe service configurations or other local weaknesses could allow a normal account to obtain higher privileges.
Controlled validation
ATT&CK: T1068, T1548 where applicable




5. Service and scheduled-task misconfiguration

Examine service execution identities, writable service files, task permissions and configurations that might allow unintended execution or privilege changes.
Configuration analysis
ATT&CK: T1569, T1053 where applicable




6. Protected resource access

Determine whether the discovered path ultimately allows access to a protected test file or resource. Record the identity and permissions required.
Objective verification
Final objective: reach a designated non-production test asset.
