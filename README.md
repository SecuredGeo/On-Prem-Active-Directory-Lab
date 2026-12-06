# 🛡️ IAM Active Directory Lab (On-Prem)

![Windows Server 2022](https://img.shields.io/badge/Windows%20Server-2022-0078D4?logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-AD%20DS-blue)
![DNS](https://img.shields.io/badge/DNS-Server-green)
![RBAC](https://img.shields.io/badge/Access%20Control-RBAC-orange)
![Group Policy](https://img.shields.io/badge/Group%20Policy-GPO-purple)

A hands-on homelab that simulates a real enterprise identity environment using **Active Directory Domain Services (AD DS)**, **DNS**, **Group Policy**, and **Role-Based Access Control (RBAC)** on Windows Server 2022.

The goal is to demonstrate practical skills in Identity & Access Management: user provisioning, security hardening, and enterprise access controls.

---

## 📋 Table of Contents

1. [Lab at a Glance](#-lab-at-a-glance)
2. [Server Setup: Domain Controller Deployment](#-1-server-setup--domain-controller-deployment)
3. [Organizational Unit (OU) Structure](#-2-organizational-unit-ou-structure)
4. [User Provisioning & RBAC](#-3-user-provisioning--rbac)
5. [Secure File Shares with NTFS Permissions](#-4-secure-file-shares-with-ntfs-permissions)
6. [Password & Account Lockout Policies](#-5-password--account-lockout-policies)
7. [Group Policy Objects (GPOs)](#%EF%B8%8F-6-group-policy-objects-gpos)
8. [IAM Concepts Demonstrated](#-7-iam-concepts-demonstrated)
9. [Summary](#-8-summary)

---

## 🧾 Lab at a Glance

| Item | Detail |
|---|---|
| **Operating system** | Windows Server 2022 |
| **Domain** | `homelab.local` |
| **Roles installed** | AD DS, DNS Server, File and Storage Services |
| **Organizational Units** | HR, Interns, IT, Sales, Workstations |
| **Security groups** | `HR_Managers`, `HR_Staff` |
| **Policies configured** | Default Domain Policy (password and lockout), IT Security Policy GPO |

---

## 🔰 1. Server Setup — Domain Controller Deployment

**Windows Server Manager: Role Overview**

![Server Manager dashboard](https://github.com/user-attachments/assets/381c5d21-e1ac-419c-b54f-1e696a7ae3ec)

After installing Windows Server 2022, the machine was promoted to a Domain Controller for the domain **`homelab.local`**.

Core identity roles installed:

- **Active Directory Domain Services (AD DS)**
- **DNS Server**
- **File and Storage Services**

These services form the backbone of authentication, directory management, and network resource access.

---

## 🏢 2. Organizational Unit (OU) Structure

**Custom OU structure for departments**

![Organizational Units](https://github.com/user-attachments/assets/986afc0c-7f8c-44a5-88d9-d5073bb04313)

A clean, scalable OU structure was created to reflect real enterprise departments:

- `HR`
- `Interns`
- `IT`
- `Sales`
- `Workstations`

This layout supports targeted Group Policy Objects (GPOs), role-based access control, and lifecycle management.

---

## 👥 3. User Provisioning & RBAC

### Creating new user accounts

![New user: Sarah Love](https://github.com/user-attachments/assets/919baab2-7033-46bf-a2a1-d2f6ef76c986)

![Password settings for Sarah Love](https://github.com/user-attachments/assets/f4269f36-f312-490c-8332-fc01fa7111cf)

Users were provisioned inside their appropriate OUs with secure password settings and a first-login password reset requirement.

IAM tasks demonstrated:

- Creating new user identities
- Assigning usernames (UPNs)
- Enforcing password reset on first logon
- Storing users in department-specific OUs

### HR users & security groups

Security groups were created to enforce RBAC:

| Group | Purpose |
|---|---|
| `HR_Managers` | HR management access |
| `HR_Staff` | HR staff access |

Access is managed by **roles, not individual accounts**, which is a core IAM practice.

---

## 📂 4. Secure File Shares with NTFS Permissions

### HR Managers folder

**NTFS permission assignment**

![HR Managers folder permissions](https://github.com/user-attachments/assets/501006c8-fd60-4a8d-8286-54ca479efcf2)

NTFS permissions were configured to enforce least privilege:

| Principal | Permission |
|---|---|
| `HR_Managers` | Full Control |
| `Administrators` | Full Control |
| `Users` | Read |

### HR Shared department folder

Permissions were assigned so that only HR employees can modify files:

| Principal | Permission |
|---|---|
| `HR_Staff` | Modify / Write |
| `Administrators` | Full Control |
| `Users` | Read |

### File share overview (`C:\` drive)

Folders were created for:

- HR Managers
- HR Shared
- System and program files

These represent the departmental network drives commonly found in organizations.

---

## 🔐 5. Password & Account Lockout Policies

**Password policy configuration (Default Domain Policy)**

![Password policy](https://github.com/user-attachments/assets/a4dc3dd2-8490-4fc1-99b7-bcd907ccabe6)

Enterprise password requirements enforced:

| Setting | Value |
|---|---|
| Minimum password length | 7 characters |
| Password complexity | Enabled |
| Maximum password age | 42 days |
| Password history | 24 remembered |

Account lockout and Kerberos ticket policies were also reviewed to understand how secure authentication is enforced.

---

## 🛡️ 6. Group Policy Objects (GPOs)

**IT Security GPO, linked to the IT OU**

![Group Policy Management](https://github.com/user-attachments/assets/59323a8f-9d01-4c10-92a8-bb14f14a663a)

The **IT Security Policy** GPO was linked to the **IT** OU, applying customized security settings only to IT staff or computers inside that OU.

### Delegation for GPO access control

Configured who can read, apply, and modify the policy:

| Principal | Access |
|---|---|
| Domain Admins / Enterprise Admins | Full access |
| Authenticated Users | Apply GPO |
| SYSTEM | Default machine-level permissions |

This simulates administrative separation of duties.

---

## 🧠 7. IAM Concepts Demonstrated

| Concept | How it was shown in this lab |
|---|---|
| **User provisioning** | Creating users, assigning roles, enforcing password resets |
| **Role-Based Access Control (RBAC)** | Using security groups for permission assignments |
| **OU design** | Separating departments for easier policy application |
| **Group Policy management** | Password policies, workstation security, delegated administration |
| **NTFS & share permissions** | Controlling file access using least-privilege principles |
| **Domain services infrastructure** | DNS and AD DS working together for authentication |

---

## 🏁 8. Summary

This Active Directory homelab simulates an enterprise identity environment where I practiced:

- Identity creation and lifecycle management
- Access provisioning using RBAC
- Security hardening with Group Policy
- Departmental file access management
- On-premises directory administration

This project showcases hands-on experience that aligns directly with **IAM Analyst**, **Active Directory Administrator**, and **IT Security** roles.
