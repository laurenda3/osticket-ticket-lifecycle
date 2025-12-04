# osTicket: Ticket Lifecycle Examples

![osTicket](https://img.shields.io/badge/osTicket-v1.17-blue)
![Platform](https://img.shields.io/badge/platform-Help%20Desk-orange)

## 📖 Overview
This tutorial demonstrates the complete lifecycle of support tickets in osTicket, from creation by end-users through assignment, work, and resolution by agents.

---

## 👤 Part 1: End-User Perspective - Creating Tickets

### Support Center Portal
End-users access the support center to submit ticket requests.

![Support Center Home](assets/01-support-center-home.png)
*The user-facing support center interface*

### Creating a High-Priority Ticket
**Scenario:** Critical Business Outage

![Critical Ticket Creation](assets/02-create-critical-ticket.png)
*Creating a high-priority ticket for a banking system outage*

- **Help Topic:** Report a Problem / Access Issue
- **Issue Summary:** "Entire mobile/online banking system is down"
- **Details:** Customers are reporting they cannot access mobile banking
- **Priority:** High (automatically escalated based on help topic)

### Creating a Normal-Priority Ticket
**Scenario:** Software Installation Request

![Normal Ticket Creation](assets/03-create-normal-ticket.png)
*Creating a standard ticket for software installation*

- **Help Topic:** General Inquiry
- **Issue Summary:** "General inquiry or password reset"  
- **Details:** Please install Adobe Reader on my new laptop
- **Priority:** Normal

### Ticket Confirmation
![Ticket Confirmation](assets/04-ticket-confirmation.png)
*User receives confirmation that their ticket has been created*

---

## 🎫 Part 2: Agent Perspective - Managing Tickets

### Tickets Queue
Agents see all incoming tickets in their queue, organized by priority.

![Agent Tickets Queue](assets/05-agent-tickets-queue.png)
*Agent dashboard showing open tickets with priority levels*

Notice:
- **High Priority** tickets are highlighted (Banking system outage)
- **Normal Priority** tickets listed below
- Each ticket shows: ID, Last Updated, Subject, From, Priority, Assigned To

### Viewing Ticket Details
![Ticket Details View](assets/06-ticket-details-view.png)
*Detailed view of the critical banking outage ticket*

Key Information:
- **Status:** Open
- **Priority:** High
- **Department:** Support
- **SLA Plan:** Default SLA
- **Due Date:** Displayed with deadline
- **Assigned To:** Can be assigned to specific agents

### Agent Response & Resolution
![Agent Response and Resolution](assets/07-agent-response-resolution.png)
*Agent responding to the ticket and marking it as resolved*

Workflow:
1. **Assignment:** Ticket assigned to "Laurenda Landry"
2. **Initial Response:** "We are investigating the issue. Our team has been notified."
3. **Resolution Update:** "We were able to restore access to customers."
4. **Ticket Status:** Changed to **Resolved**
5. **Communication:** Customer notified via email

### Closed Tickets
![Closed Tickets](assets/08-closed-tickets.png)
*Viewing resolved/closed tickets for tracking and metrics*

---

## 🔄 Complete Lifecycle Summary

```
1. User submits ticket → 2. Ticket enters queue → 3. Agent assigned → 
4. Agent investigates → 5. Agent responds → 6. Issue resolved → 
7. Ticket closed → 8. User notified
```

## 📊 Key Takeaways
- **Priority Levels** determine ticket urgency and SLA requirements
- **Help Topics** automatically route tickets to appropriate departments
- **SLA Plans** ensure timely responses based on severity
- **Ticket Thread** maintains complete communication history
- **Status Changes** track progress from Open → Resolved → Closed

## ✅ Skills Demonstrated
- End-user support request submission
- Ticket prioritization and triage
- Agent assignment and collaboration
- Customer communication best practices
- Issue tracking and resolution workflows
