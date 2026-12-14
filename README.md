# Zero Standing Privilege & Automated JML in Microsoft Entra ID

## Executive Summary

This project demonstrates an enterprise-ready Identity and Access Management (IAM) baseline in **Microsoft Entra ID** designed to eliminate two of the most common federal and enterprise audit findings: **privilege creep** and **24/7 standing administrative access**.

Using a Microsoft Entra ID P2 environment, this lab automates Joiner-Mover-Leaver (JML) group provisioning, enforces MFA via Conditional Access with emergency break-glass continuity, implements Just-in-Time (JIT) privileged elevation through Privileged Identity Management (PIM), and validates quarterly access recertification with Access Reviews.

---

## Business Problem Solved

1. **Privilege Creep:** When users change departments, manual provisioning workflows often leave legacy group memberships and application permissions intact.
2. **Standing Admin Exposure:** Permanent, always-on privileged roles expand the blast radius of compromised credentials and violate Zero Trust and least-privilege mandates.

---

## Lab Architecture & Technologies

* **Identity Provider:** Microsoft Entra ID (P2 Trial)
* **Access Controls:** Dynamic Security Groups, Conditional Access, Break-Glass Emergency Account
* **Governance & Auditing:** Privileged Identity Management (PIM), Access Reviews, Entra ID Sign-in & Audit Logs
* **Compliance Framework:** NIST SP 800-53 Rev. 5

---

## Implementation Steps & Verification

### Phase 1: Automated JML (Dynamic Security Groups)

Created attribute-driven security groups (`SG-Dept-IT` and `SG-Dept-Finance`) using dynamic membership rules:

* `SG-Dept-IT`: `(user.department -eq "IT")`
* `SG-Dept-Finance`: `(user.department -eq "Finance")`

Simulated a **Mover** event by updating test user Alex Rivera's `Department` attribute from `IT` to `Finance` and confirmed automatic group reassignment without manual intervention.

![Dynamic Security Group Rule - IT](screenshots/01-dynamic-group-rule.png)

![Dynamic Security Group Rule - Finance](screenshots/12-dynamic-group-rule-finance.png)

![Mover Event Dynamic Group Reassignment](screenshots/07-mover-dynamic-group.png)

---

### Phase 2: Conditional Access & Break-Glass Continuity

Disabled Security Defaults and deployed `CA01 - Require MFA for All Users` targeting all cloud apps, explicitly excluding `Break Glass Admin 01` to prevent tenant lockout.

* Validated policy impact in **Report-only** mode first.
* Switched policy to **On** and verified MFA enforcement in Entra ID Sign-in Logs.

![Conditional Access MFA Policy](screenshots/02-ca-policy.png)

![Entra ID Sign-in Log Conditional Access Success](screenshots/03-signin-log.png)

---

### Phase 3: Just-in-Time Admin Elevation (PIM)

Configured the **User Administrator** role in PIM with a **1-hour maximum activation duration**, mandatory **Azure MFA**, and required **business justification**.

* Assigned Taylor Brooks as **Eligible** (eliminating standing active access).
* Activated the role with a ticket justification (`Lab test: Resetting password for ticket INC-1042`) and verified the event in **PIM Resource Audit** logs.

![PIM Active Assignment 1-Hour Timer](screenshots/04-pim-activation.png)

![PIM Resource Audit Log](screenshots/05-pim-audit.png)

---

### Phase 4: Access Recertification (Access Reviews)

Created an Assigned security group (`SG-App-Payroll`) and ran `Q4 Payroll App Access Review` with **Auto apply results to resource** enabled.

* Approved Jordan Lee (Finance) and overrode the system's approval recommendation to deny Alex Rivera (`User no longer requires Payroll app access`), confirming automated revocation and access denial.

![Access Review Override Reason](screenshots/09-access-review-override-reason.png)

![Access Review Results](screenshots/06-access-review.png)

![Access Denial Verification](screenshots/10-access-denial.png)

---

## NIST SP 800-53 Rev. 5 Compliance Mapping

| Lab Phase | Entra ID Control | NIST SP 800-53 Rev. 5 | Compliance Objective Met | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **1. Automated JML** | Dynamic Security Groups | `AC-2`, `AC-2(1)`, `AC-6` | Automated attribute-based provisioning/deprovisioning to prevent privilege creep | `01-dynamic-group-rule.png`, `07-mover-dynamic-group.png`, `12-dynamic-group-rule-finance.png` |
| **2. Conditional Access** | MFA Policy + Break-Glass Exclusion | `IA-2(1)`, `IA-2(2)`, `AU-6` | Enforces MFA for all users while maintaining emergency access continuity and log verification | `02-ca-policy.png`, `03-signin-log.png` |
| **3. Just-in-Time Admin** | Privileged Identity Management (PIM) | `AC-2(7)`, `AC-6(5)`, `AC-6(9)` | Eliminates standing admin access via time-bound elevation, MFA, and justification audit trails | `04-pim-activation.png`, `05-pim-audit.png`, `08-pim-duplicate-mistake.png`, `11-pim-duplicate-resolved.png` |
| **4. Access Reviews** | Entra ID Access Reviews (Auto-Apply) | `AC-6(7)`, `AU-2` | Periodic recertification, documented decision overrides, and automated revocation of unnecessary privileges | `06-access-review.png`, `09-access-review-override-reason.png`, `10-access-denial.png` |

---

## Lessons Learned & Troubleshooting Improvements

### 1. Resolving the "Security Defaults Disabled" Warning & Coverage Gap

* **Issue:** Microsoft Entra ID does not allow Security Defaults and Conditional Access policies to run simultaneously, and disabling Security Defaults triggers a warning because tenant-wide MFA protection is temporarily removed until a Conditional Access policy is enforced.
* **Improvement:** Minimized the gap between disabling Security Defaults and enabling `CA01`, tested `CA01` in **Report-only** mode first, and verified that `Break Glass Admin 01` was excluded so switching the policy to **On** wouldn't lock out administrative access.

### 2. Preventing Duplicate PIM Role Assignments

* **Issue:** Assigning a user to a privileged role twice (for example, creating a duplicate assignment or leaving an **Active** assignment alongside an **Eligible** one) creates confusion and risks leaving standing admin access enabled.
* **Improvement:** Audited the **User Administrator** assignment list to remove the duplicate entry so only a single **Eligible** assignment remained for Taylor Brooks, and verified how PIM temporarily creates an **Active** assignment only during the 1-hour elevation window before automatically removing it upon expiration.

![Duplicate PIM Assignment Troubleshooting](screenshots/08-pim-duplicate-mistake.png)

![Duplicate PIM Assignment Resolved](screenshots/11-pim-duplicate-resolved.png)

### 3. Documenting Recommendation Overrides in Access Reviews

* **Issue:** Because Taylor Brooks had recently signed in during testing, Entra ID's decision helper recommended **Approve**, requiring a manual override and written justification to deny access.
* **Improvement:** Overrode the recommendation with a clear business reason (`User no longer requires Payroll app access`), reinforcing that recent sign-in activity alone does not equal current business need after a department move.

### 4. Usage Location Requirement

Entra ID licenses cannot be assigned to users until their `Usage location` attribute is populated.

### 5. Assigned vs. Dynamic Groups in Governance

Access Reviews can only auto-revoke memberships from **Assigned** groups; Dynamic group memberships are governed strictly by user attributes.
