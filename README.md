# Enterprise Network Access Control (NAC) with Windows Server 2025, NPS and RADIUS

## Project status

**Completed:** Windows Server role preparation, Active Directory organization, NPS installation and registration, departmental network-policy configuration, RADIUS client-entry configuration, and AD CS Enterprise CA configuration.

**Not yet demonstrated:** End-to-end authentication by a physical 802.1X-capable access point or managed switch. The supplied screenshots also include attempts to explore VPN/RRAS; those unfinished connection attempts have intentionally been left out of this README and the selected evidence folder.

This distinction matters: configuring an NPS policy is not the same as proving that a network device has successfully sent a RADIUS request and enforced the response.

---

## 1. Project overview

This project builds the server-side foundation for an enterprise Network Access Control (NAC) environment. It uses Microsoft Windows Server 2025 to centralize identity and network-access decisions.

In a typical organization, employees should not automatically receive network access simply because they connect a cable or join a wireless network. The organization needs a way to verify who is connecting and determine whether that identity is allowed to access the network.

In this lab:

- **Active Directory Domain Services (AD DS)** stores domain identities and departmental security groups.
- **Network Policy Server (NPS)** evaluates network-access requests against configured policies.
- **RADIUS** is the protocol used by a network access device to communicate with NPS.
- **Active Directory Certificate Services (AD CS)** provides a certificate authority that can issue certificates used to establish trusted, protected authentication.
- **PEAP** is the selected EAP method in the documented authentication configuration.

The goal is to build and document the core identity, policy, RADIUS and certificate components, then identify what is still required for a complete live access test.

## 2. Problem statement

Organizations need to control access to internal networks and apply consistent access rules. Without centralized authentication, access decisions may be scattered across individual devices, making administration and auditing harder.

A centralized NPS/RADIUS design allows a compatible network access device to ask one policy server whether a user should be allowed to connect. NPS can use Active Directory user and group information when evaluating that request.

This lab represents that design using departmental groups and network policies.

## 3. Project objectives

1. Prepare Windows Server 2025 with the required server roles.
2. Organize the domain using Organizational Units (OUs).
3. Create departmental security groups for access-policy use.
4. Install NPS and register it in Active Directory.
5. Create a RADIUS client entry in NPS.
6. Install and configure AD CS as an Enterprise Certification Authority.
7. Configure NPS network-policy and PEAP-related settings.
8. Verify the server-side services and document the work with screenshots.
9. Identify the remaining components needed for a genuine end-to-end authentication test.

## 4. Lab environment

| Item | Lab value |
|---|---|
| Server operating system | Windows Server 2025 |
| Client operating system | Windows 11 |
| Active Directory domain | `marinus.com` |
| Windows Server IPv4 address | `172.22.119.10` |
| Directory service | Active Directory Domain Services |
| Authentication/policy service | Network Policy Server (NPS) |
| RADIUS protocol | RADIUS |
| Certificate service | Active Directory Certificate Services |
| Configured EAP method | PEAP |

The Windows 11 machine was used to check basic connectivity and name resolution to the server. The screenshots provided do not establish a successful VPN login or a successful 802.1X login through a physical access point.

### High-level architecture

```text
                Employee / Windows 11 device
                           |
                           | 802.1X / EAP (when a compatible
                           | switch or wireless AP is available)
                           v
             Network Access Device (NAS)
              Managed switch / Wi-Fi AP
                           |
                           | RADIUS authentication request
                           | UDP 1812 (commonly)
                           v
                Windows Server 2025
                 Network Policy Server
                           |
             +-------------+--------------+
             |                            |
             v                            v
       Active Directory             Enterprise CA
       User/group lookup            Certificates for
       and identity data            trusted PEAP server identity
```

**Architecture note:** The network access device (for example, an enterprise wireless access point, managed switch, or VPN server) is the RADIUS client. A Windows 11 workstation by itself is not the RADIUS client in this design. It acts as the supplicant/client endpoint.

## 5. Important technologies explained

### 5.1 Network Access Control (NAC)

NAC is a way to control whether a device or user is allowed to access a network. A common 802.1X deployment checks the identity of a user or device before opening the network connection.

NAC is not one single Windows Server role. It is a design involving the endpoint, the network access device, an authentication service, identity information and enforcement rules.

### 5.2 802.1X

IEEE 802.1X is a port-based network access-control standard used on wired Ethernet and enterprise Wi-Fi.

Its three main roles are:

- **Supplicant:** The endpoint requesting access, such as the Windows 11 laptop.
- **Authenticator:** The switch or wireless access point that controls the port or wireless association.
- **Authentication server:** Usually a RADIUS server such as Windows NPS, which makes the authentication decision.

The access point or switch enforces the result. NPS evaluates the request and returns an accept or reject decision; NPS does not physically switch the endpoint's network port.

### 5.3 RADIUS

RADIUS stands for Remote Authentication Dial-In User Service. It is a protocol that carries authentication, authorization and accounting information between a network access server and a RADIUS server.

Common default ports are:

- UDP 1812 for authentication and authorization.
- UDP 1813 for accounting.

A RADIUS client is the network access device sending requests to NPS. It is not the employee's Windows 11 computer in a standard 802.1X design.

A RADIUS shared secret is configured on both the RADIUS client and NPS. It must match exactly and must be protected like a password. Never publish it in source control, screenshots, or a public README.

### 5.4 NPS

Network Policy Server is Microsoft's RADIUS server and policy service. It can authenticate and authorize connection requests using policies and domain identity information.

NPS evaluates conditions such as Windows group membership and the connection type. It then applies the matching policy's access permission and authentication settings.

### 5.5 Active Directory

Active Directory stores domain accounts and security groups. In this lab, departmental security groups are intended to determine which users are eligible under the relevant NPS network policies.

For example, a policy can require a user to be a member of an approved group such as `HR_Network`. The exact group names and policy conditions should be checked in the NPS console before treating the policy as a final access rule.

### 5.6 PEAP

PEAP stands for Protected Extensible Authentication Protocol. PEAP creates a TLS-protected tunnel between the client and the authentication server. An inner authentication method is then used inside that protected tunnel.

The documented configuration includes PEAP and Microsoft EAP-MSCHAPv2 as the inner method. For a secure deployment, the client must validate the NPS server certificate and trust the issuing CA. Users should not be trained to ignore certificate warnings.

### 5.7 AD CS and Enterprise CA

Active Directory Certificate Services (AD CS) is the Windows Server role that provides certificate authority services. An Enterprise CA integrates with Active Directory and can issue certificates to domain users and computers according to certificate templates and permissions.

For PEAP, the NPS server needs a suitable server-authentication certificate. The client must trust the issuing CA and validate the server identity. Installing a CA alone does not automatically prove that the correct certificate has been issued, selected by NPS, and trusted by every client.

### 5.8 AAA

AAA means:

- **Authentication:** Who are you?
- **Authorization:** What are you allowed to access?
- **Accounting:** What happened during the connection?

NPS and RADIUS are commonly used to support centralized AAA for network access.

---

## 6. Implementation walkthrough

The sections below describe the completed server-side work represented by the supplied screenshots. Where a screenshot does not prove a final state, the text says so rather than assuming success.

### 6.1 Add the required Windows Server roles

The required Windows Server roles and features were selected through Server Manager's **Add Roles and Features** wizard.

The core services used in this project are:

- Active Directory Domain Services (AD DS), for domain identity and directory data.
- DNS Server, for domain name resolution.
- Network Policy and Access Services, which includes NPS.
- Active Directory Certificate Services, for the Enterprise CA.

The role wizard separates selecting a role from selecting its role services. Review the role-service selections before installation and confirm the installation result in Server Manager.

**Why this matters:** NPS needs directory information to evaluate domain users and groups. Certificate services provide the trust infrastructure required for certificate-based server identity in protected EAP methods.

Evidence:

![03 Select Server Roles](screenshots/03-select-server-roles.jpg)


![05 Add Roles And Features](screenshots/05-add-roles-and-features.jpg)


![09 Certificate Authority Role](screenshots/09-certificate-authority-role.jpg)

### 6.2 Create Active Directory Organizational Units

Organizational Units (OUs) provide a logical way to organize directory objects. They can be used to delegate administration and apply Group Policy.

Departmental OUs help keep users and computers organized. OUs are containers; they are not themselves security groups and should not be confused with the groups used in NPS policy conditions.

The screenshots show the creation and resulting view of the OUs in Active Directory Users and Computers.

**Why this matters:** A structured directory is easier to administer and makes it clearer where departmental user accounts belong.

Evidence:

![19 Create Organizational Units](screenshots/19-create-organizational-units.jpg)


![29 Active Directory Organizational Units](screenshots/29-active-directory-organizational-units.jpg)

### 6.3 Create departmental security groups

Security groups make it easier to assign permissions and apply policy to a set of users instead of maintaining each user separately.

The project uses departmental network groups, including the HR and Finance groups shown in the policy screenshots. The intended pattern is:

1. Create a security group for a department.
2. Add the relevant domain users to that group.
3. Use the group as a condition in the corresponding NPS network policy.
4. Maintain access by updating group membership.

Use Global scope for groups that contain users from the same domain and are used to grant access to resources in that domain, unless the organization's design requires another scope.

**Why this matters:** When an employee joins or leaves a department, an administrator can update group membership rather than rewriting the NPS policy.

Evidence:

![02 Create Security Group](screenshots/02-create-security-group.jpg)


![04 Add Domain Groups](screenshots/04-add-domain-groups.jpg)

### 6.4 Install NPS

NPS is installed through Server Manager under **Network Policy and Access Services**. After installation, open it from **Server Manager → Tools → Network Policy Server**.

The NPS console contains the main configuration areas:

- **RADIUS Clients and Servers:** Defines devices that send RADIUS requests and any remote RADIUS server relationships.
- **Policies → Connection Request Policies:** Determines how incoming requests are processed or forwarded.
- **Policies → Network Policies:** Determines whether a connection request is allowed and which authentication methods apply.
- **Accounting:** Controls logging/accounting configuration.

**Why this matters:** Installing NPS provides the centralized policy and RADIUS service, but it still needs RADIUS client definitions and correctly ordered policies.

### 6.5 Register NPS in Active Directory

NPS should be registered in Active Directory when it needs to access user account dial-in properties and group membership information.

The registration action is available by right-clicking **NPS (Local)** in the NPS console and selecting **Register server in Active Directory**. Confirm the authorization prompt.

The supplied screenshot documents this registration action.

**Why this matters:** Without the required directory permissions, NPS may not be able to retrieve the AD information needed to evaluate domain-user requests correctly.

Evidence:

![28 Register Nps In Active Directory](screenshots/28-register-nps-in-active-directory.jpg)


![30 Authorize Nps In Active Directory](screenshots/30-authorize-nps-in-active-directory.jpg)

### 6.6 Verify the NPS service

The Windows service name for NPS is `IAS`. The service was checked from an elevated PowerShell session with:

```powershell
Get-Service IAS
```

A healthy running service should report `Running` in the Status column.

You can also inspect it with:

```powershell
Get-Service -Name IAS | Format-List Name, DisplayName, Status, StartType
```

This verifies that the NPS service is running. It does not, by itself, prove that a RADIUS client has successfully authenticated a user.

Evidence:

![07 Verify Nps Service](screenshots/07-verify-nps-service.jpg)

### 6.7 Add a RADIUS client in NPS

In the NPS console, navigate to:

**RADIUS Clients and Servers → RADIUS Clients → New**

A RADIUS client entry identifies a network access server that is allowed to send RADIUS requests to NPS.

The entry requires information such as:

- **Friendly name:** A clear label for the network access device.
- **Address:** The actual IP address or DNS name of that device.
- **Vendor:** The device vendor, where applicable.
- **Shared secret:** The secret configured on both NPS and the network access device.

**Important design detail:** The address entered here must be the address from which the RADIUS requests will reach NPS. It must not be guessed or copied from an unrelated workstation. The screenshots document creation of a RADIUS client entry, but without a physical access point or managed switch the real device-to-NPS exchange was not tested.

For a typical RADIUS deployment, allow the required traffic between the network access device and NPS, commonly UDP 1812 for authentication and UDP 1813 for accounting. Confirm the ports and source address required by the actual device.

**Why this matters:** NPS uses the RADIUS client definition and shared secret to recognize and protect communication with the network access device.

Evidence:

![12 Radius Client Configuration](screenshots/12-radius-client-configuration.jpg)


![15 Radius Client Created](screenshots/15-radius-client-created.jpg)


![31 Radius Client Vendor Settings](screenshots/31-radius-client-vendor-settings.jpg)

### 6.8 Install Active Directory Certificate Services

AD CS was selected and installed through Server Manager. The post-installation configuration was then opened to configure the Certification Authority.

The screenshots document the CA configuration workflow, including:

- Selecting the CA role service.
- Choosing the Enterprise CA deployment type.
- Creating a new private key.
- Reviewing cryptographic settings.
- Reviewing the CA database and log locations.
- Reviewing the configuration summary.
- Completing the CA configuration.

The private key is especially important: it protects the CA's signing capability. It should be secured and backed up according to an organization's certificate-authority recovery plan.

**Why this matters:** A trusted CA can issue the server certificate used by NPS for PEAP. The certificate infrastructure is part of the trust chain between the client and the authentication server.

Evidence:

![01 Adcs Configuration](screenshots/01-adcs-configuration.jpg)


![06 Post Install Adcs Configuration](screenshots/06-post-install-adcs-configuration.jpg)


![13 Adcs Installation Progress](screenshots/13-adcs-installation-progress.jpg)


![14 Create Ca Private Key](screenshots/14-create-ca-private-key.jpg)


![20 Ca Cryptography Settings](screenshots/20-ca-cryptography-settings.jpg)


![21 Ca Database Locations](screenshots/21-ca-database-locations.jpg)


![22 Ca Configuration Defaults](screenshots/22-ca-configuration-defaults.jpg)


![24 Enterprise Ca Configuration](screenshots/24-enterprise-ca-configuration.jpg)


![25 Ca Configuration Summary](screenshots/25-ca-configuration-summary.jpg)


![26 Ca Installation Complete](screenshots/26-ca-installation-complete.png)

### 6.9 Configure NPS authentication methods and PEAP

The supplied screenshots show PEAP being selected as an EAP type and the authentication-method configuration being reviewed.

The documented method is:

- Outer EAP method: Protected EAP (PEAP).
- Inner method: Microsoft EAP-MSCHAPv2.

The NPS server must present a suitable server certificate for PEAP. A client must trust the issuing CA and validate the server identity. The certificate should have the Server Authentication Enhanced Key Usage and be valid for the name clients are configured to expect.

Do not disable certificate validation merely to make a test connect. That would weaken the protection PEAP is intended to provide.

**Why this matters:** PEAP protects the inner authentication exchange inside a TLS tunnel. Correct certificate validation helps prevent a client from sending credentials to an untrusted or impersonated server.

Evidence:

![08 Nps Authentication Settings](screenshots/08-nps-authentication-settings.jpg)


![10 Configure Authentication Methods](screenshots/10-configure-authentication-methods.jpg)


![23 Peap Eap Type](screenshots/23-peap-eap-type.jpg)


![32 Select Peap Authentication](screenshots/32-select-peap-authentication.jpg)


![33 Peap Configuration](screenshots/33-peap-configuration.jpg)

### 6.10 Configure departmental NPS network policies

Network policies determine whether NPS grants or denies a connection after evaluating its conditions and constraints.

The screenshots show departmental policy creation and configuration, including a Finance policy and a view of the departmental network policies.

A typical departmental policy design uses:

- A descriptive policy name, such as `HR Network Access` or `Finance Network Access`.
- A Windows Groups condition containing the corresponding departmental security group.
- An access permission appropriate to the policy.
- The EAP authentication method supported by the deployment.

For a policy that grants access to a department, the relevant group membership should be a condition. A user who is not a member of the required group should not match that policy.

**Policy order matters:** NPS evaluates policies in processing order. A broad policy placed above a more specific policy can match first and produce an unintended result. Review the order and conditions of all policies before deployment.

The screenshots show policy configuration steps, but they do not prove that live requests from a network access device were successfully granted or denied.

Evidence:

![11 Department Network Policies](screenshots/11-department-network-policies.jpg)


![16 Finance Network Policy](screenshots/16-finance-network-policy.jpg)


![17 Network Policy Configuration](screenshots/17-network-policy-configuration.jpg)


![18 Nps Policy Management](screenshots/18-nps-policy-management.jpg)


![27 Grant Network Access](screenshots/27-grant-network-access.jpg)


![34 Select Network Policy](screenshots/34-select-network-policy.jpg)


![35 Configure Network Policy Conditions](screenshots/35-configure-network-policy-conditions.jpg)


![36 Configure Network Policy Settings](screenshots/36-configure-network-policy-settings.jpg)


![38 Nps Configuration Overview](screenshots/38-nps-configuration-overview.jpg)

---

## 7. Verification and troubleshooting reference

The following commands are useful when continuing the lab. They are included as verification guidance; do not interpret them as proof that every test has already been performed.

### Check the NPS service

Run PowerShell as Administrator:

```powershell
Get-Service IAS
```

Expected healthy status:

```text
Status : Running
Name   : IAS
```

### Check server network configuration

```cmd
ipconfig /all
```

Confirm the server uses the intended static IPv4 address, subnet mask, default gateway (if applicable), and the correct DNS configuration for the AD domain.

### Check domain name resolution from Windows 11

```cmd
nslookup marinus.com
```

The DNS response should point to the domain's DNS infrastructure. In an AD lab, the client should use the domain controller/DNS server for domain name resolution.

### Check basic server connectivity from Windows 11

```cmd
ping 172.22.119.10
```

A successful ping verifies basic IP reachability when ICMP is permitted. A failed ping does not always prove that the server is unreachable because Windows Firewall may block ICMP echo requests.

### Where to investigate NPS authentication events

On Windows Server, use Event Viewer and inspect the Network Policy and Access Services logs under the relevant server-role event views. NPS commonly records:

- **6272:** Network Policy Server granted access to a user.
- **6273:** Network Policy Server denied access to a user.

These event IDs are useful during a real authentication test. The event details can help identify the user, network policy, RADIUS client and reason for a rejection.

NPS accounting/logging can also be configured to record connection information. Review the configured log location and protect the logs because they may contain identifying and network-activity information.

### Common troubleshooting checks

| Symptom | What to check |
|---|---|
| NPS service is stopped | Check `Get-Service IAS` and Windows service events. |
| RADIUS request is not received | Check the network access device's configured NPS address, routing and firewall rules. |
| RADIUS client is rejected | Confirm the source IP matches the NPS RADIUS client entry. |
| Shared-secret error | Re-enter the same secret on the network device and NPS. |
| User is denied | Review the matching NPS policy, processing order, AD group membership and account status. |
| PEAP certificate warning | Check certificate validity, Server Authentication purpose, certificate name and client trust chain. |
| Domain name cannot be resolved | Check that Windows 11 uses the AD DNS server and that the domain DNS records are available. |

---

## 8. Work remaining to complete end-to-end NAC testing

The following work is intentionally marked as pending because the supplied screenshots do not show a completed live authentication test.

1. Obtain access to a RADIUS-capable wireless access point or managed switch, or choose a supported VPN/RRAS design and finish that integration.
2. Configure that network access device as a RADIUS client using its actual source IP address and a strong matching shared secret.
3. Confirm RADIUS communication from the device to NPS.
4. Issue or select the correct NPS server-authentication certificate and ensure Windows 11 trusts the issuing CA.
5. Configure the Windows 11 supplicant for the chosen 802.1X/PEAP profile if testing wired or wireless 802.1X.
6. Test an authorized departmental user and an unauthorized user.
7. Confirm the results in NPS events (for example, 6272 and 6273) and accounting logs.
8. Verify that the network access device enforces the result, rather than relying only on the NPS event.

**Scope clarification:** A VPN/RRAS implementation is an alternative way to demonstrate RADIUS authentication, but it is not the same as a physical wired/wireless 802.1X test. Keep the chosen test architecture clear in the final report.

## 9. Security recommendations

- Use unique, high-entropy RADIUS shared secrets and store them securely.
- Never commit passwords, shared secrets, private keys, certificate export files containing private keys, or sensitive logs to GitHub.
- Use a trusted NPS server certificate and validate the server identity on clients.
- Use departmental security groups and least-privilege access rules.
- Review NPS policy order and remove obsolete or overly broad policies.
- Restrict RADIUS traffic to known network access devices.
- Enable appropriate NPS accounting and review authentication failures.
- Keep Windows Server, Windows 11 and network devices patched.
- Back up AD CS configuration and CA private-key material securely.

## 10. Skills and knowledge demonstrated

This project provides practical exposure to:

- Windows Server 2025 role and feature management.
- Active Directory domain structure and administration.
- Organizational Units and security-group management.
- Network Policy Server installation and configuration.
- RADIUS client concepts and shared-secret handling.
- Network access policy design and processing order.
- PEAP and EAP-MSCHAPv2 concepts.
- Active Directory Certificate Services and Enterprise CA setup.
- Certificate trust and server authentication concepts.
- Windows service verification and basic DNS/IP troubleshooting.
- Technical documentation, evidence management and security reporting.

## 11. Conclusion

The completed work establishes the main Windows Server components needed for centralized network-access authentication: Active Directory, NPS, departmental policy configuration, a RADIUS client entry, and an Enterprise CA.

The next major milestone is to connect a real compatible network access device—or complete a clearly documented VPN/RRAS alternative—and verify successful and unsuccessful authentication end to end.

This README distinguishes configured components from tests that are still pending. That makes the project evidence accurate and suitable for continued development in a cybersecurity portfolio.

---

## Screenshot evidence

The `screenshots/` directory contains selected images supporting the completed Active Directory, NPS, RADIUS, AD CS and PEAP configuration sections. RRAS/VPN connection-attempt screenshots were excluded from this evidence set because that part of the lab was not completed.
