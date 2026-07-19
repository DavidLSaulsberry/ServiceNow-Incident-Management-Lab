# ServiceNow Incident Management Lab

**ServiceNow | Active Directory Users and Computers (ADUC) | Incident Management**

Hi,

Here is a hands-on IT support lab where I used ServiceNow and Active Directory Users and Computers (ADUC) to simulate an enterprise incident management workflow involving a user account lockout.

The project focused on creating and managing incidents, documenting troubleshooting steps, unlocking a user account in Active Directory, and resolving the incident following common IT Service Management (ITSM) practices.

---

## Table of Contents

1. [Lab Overview](#lab-overview)

2. [Environment](#environment)

3. [Architecture](#architecture)

4. [Part 1 — Incident Creation](#part-1--incident-creation)

5. [Part 2 — Incident Investigation](#part-2--incident-investigation)

6. [Part 3 — Active Directory Remediation](#part-3--active-directory-remediation)

7. [Part 4 — Incident Resolution](#part-4--incident-resolution)

8. [Key Lessons Learned](#key-lessons-learned)

9. [Tools Used](#tools-used)

10. [What I'd Improve in Production](#what-id-improve-in-production)

---

# Lab Overview

The goal of this lab was to simulate a real-world IT support workflow using ServiceNow and Active Directory Users and Computers (ADUC).

The environment included:

* ServiceNow Incident Management

* Active Directory Users and Computers (ADUC)

* User account lockout troubleshooting

* Incident documentation

* Ticket prioritization

* Incident resolution and closure

The project provided hands-on experience with:

* IT Service Management (ITSM)

* ServiceNow navigation

* Incident Management

* Active Directory administration

* User account management

* Technical documentation

* Help Desk support workflows

---

# Environment

| Component           | Detail                                      |
| ------------------- | ------------------------------------------- |
| Ticketing Platform  | ServiceNow                                  |
| Directory Service   | Active Directory Users and Computers (ADUC) |
| Operating System    | Windows Server                              |
| Incident Type       | User Account Lockout                        |
| Process             | Incident Management                         |
| Administrative Tool | ADUC                                        |

---

# Architecture

```text
               User Reports Issue
                       │
                       ▼
             ServiceNow Incident
                       │
                       ▼
          Incident Investigation
                       │
                       ▼
    Active Directory Users & Computers
                       │
             Unlock User Account
                       │
                       ▼
         User Confirms Successful Login
                       │
                       ▼
          Resolve & Close Incident
```

---

# Part 1 — Incident Creation

A new incident was created after a user reported being locked out of their Active Directory account.

### Actions Performed

* Created a new incident in ServiceNow

* Documented the reported issue

* Assigned an incident priority

* Recorded initial incident details

> **<img width="959" height="539" alt="Screenshot 2026-07-18 171311" src="https://github.com/user-attachments/assets/cec1a39e-ff04-40ad-9c00-ed7fc65bc7d8" />**
> — ServiceNow incident created for a user experiencing an Active Directory account lockout.

---

# Part 2 — Incident Investigation

The incident was investigated and documented within ServiceNow before remediation.

### Troubleshooting Process

The work notes included:

* Verified the reported issue

* Identified the affected user account

* Planned to unlock the account using Active Directory Users and Computers (ADUC)

* Informed the user they would be notified after remediation

### Work Notes

> Located the user account in Active Directory Users and Computers. Verified the account was locked. Proceeding to unlock the account and will notify the user to attempt logging in again.

> **<img width="958" height="539" alt="Screenshot 2026-07-18 171656" src="https://github.com/user-attachments/assets/5dae2ad7-5542-4293-a2b4-97bfd37fb772" />**
> — ServiceNow work notes documenting the troubleshooting process.

---

# Part 3 — Active Directory Remediation

The user account was located within Active Directory Users and Computers and unlocked.

### Administrative Actions

* Opened ADUC

* Located the affected user

* Verified the account lockout

* Selected **Unlock Account**

* Applied the account change

### Identity Administration

This step restored user access while following a common enterprise help desk workflow for account lockout incidents.

> **<img width="1709" height="914" alt="Screenshot 2026-07-18 204121" src="https://github.com/user-attachments/assets/dace08b5-c46f-43ed-a491-b1038a165cb3" />**
> — Active Directory Users and Computers showing the user account being unlocked.

---

# Part 4 — Incident Resolution

After confirming successful login with the user, the incident was resolved in ServiceNow.

### Resolution Process

The ticket was updated with final resolution notes and marked as resolved.

### Resolution Notes

> User confirmed successful login after the Active Directory account was unlocked. Incident has been resolved and closed.

> **<img width="956" height="539" alt="Screenshot 2026-07-18 171838" src="https://github.com/user-attachments/assets/8aa6abb7-faaf-486b-8224-bedf5893bdbc" />**
> — ServiceNow incident marked as resolved after user confirmation.

---

# Key Lessons Learned

### 1. Incident documentation is essential

Accurate work notes improve communication between technicians and create an audit trail for future reference.

### 2. ServiceNow supports efficient incident management

Managing incidents through a structured workflow helps prioritize requests and track issue resolution.

### 3. Active Directory is a core IT support tool

User account administration tasks such as unlocking accounts are common responsibilities for help desk technicians.

### 4. User communication improves support outcomes

Providing updates throughout the troubleshooting process helps ensure a positive user experience.

### 5. Following the incident lifecycle improves consistency

Creating, investigating, resolving, and closing incidents using standardized processes supports efficient IT operations.

---

# Tools Used

| Tool                                        | Purpose                       |
| ------------------------------------------- | ----------------------------- |
| ServiceNow                                  | Incident Management           |
| Active Directory Users and Computers (ADUC) | User account administration   |
| Windows Server                              | Directory Services            |
| ITSM                                        | Incident Management framework |
| Active Directory                            | Identity management           |

---

# What I'd Improve in Production

### Automated Ticket Assignment

Automatically route incidents to the appropriate support group based on category and priority.

### Knowledge Base Integration

Link troubleshooting articles to incidents to improve first-call resolution rates.

### SLA Monitoring

Configure Service Level Agreements (SLAs) to monitor response and resolution times.

### Incident Reporting

Create dashboards to monitor ticket trends, resolution times, and technician performance.

### Identity Automation

Integrate ServiceNow with Active Directory to automate account management tasks through approval workflows.

---

*ServiceNow Incident Management Lab — Built as a hands-on IT support project focused on ServiceNow incident management, Active Directory account administration, and enterprise help desk workflows.*

**David Saulsberry**

[LinkedIn](https://www.linkedin.com/in/david-saulsberry/) · [GitHub](https://github.com/DavidLSaulsberry)
