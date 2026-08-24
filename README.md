# Lab 1: Requirements Engineering & UML Use-Case Modelling

## Problem Statement #07 — Hostel Maintenance & Issue Ticketing System

### Overview

This project is part of Lab 1: Requirements Engineering & UML Use-Case Modelling.

The **Hostel Maintenance & Issue Ticketing System** is designed to provide a geo-tagged ticketing pipeline for reporting hostel maintenance issues such as plumbing, electrical, and carpentry problems. The system also supports assigning maintenance staff, tracking SLA timelines, and recording resident closure sign-offs.

## Actors

The system has three main actors:

- **Hostel Resident** – Reports maintenance issues and confirms issue resolution.
- **Maintenance Warden** – Manages maintenance tickets, assigns maintenance staff, updates ticket status, and tracks SLA timelines.
- **Maintenance Staff** – Handles assigned maintenance issues and updates ticket status.

## Functional Requirements

The system contains five functional requirements:

- **FR-001:** The system shall enable residents to log maintenance tickets with room number tags, photo attachments, and categorized issue severity.
- **FR-002:** The system shall enable the Maintenance Warden to assign a maintenance staff member to a reported maintenance ticket.
- **FR-003:** The system shall allow the Maintenance Warden to update and track the status of a maintenance ticket.
- **FR-004:** The system shall allow the Hostel Resident to confirm the resolution of a maintenance ticket and provide a closure sign-off.
- **FR-005:** The system shall track the SLA timeline of each maintenance ticket based on its priority and current status.

## Non-Functional Requirements

- **NFR-001:** The system shall trigger automated escalation SMS/Email alerts if high-priority tickets exceed a 24-hour SLA without status change.
- **NFR-002:** The system shall be available at least 99% of the time during hostel operating hours.

## UML Use-Case Diagram

The UML use-case diagram represents the interaction between the actors and the Hostel Maintenance & Issue Ticketing System.

The diagram includes the following use cases:

- UC-01 – Log Maintenance Ticket
- UC-02 – Assign Maintenance Staff
- UC-03 – Update Ticket Status
- UC-04 – Confirm Issue Resolution
- UC-05 – Track SLA Timeline
- UC-06 – Validate Ticket Details
- UC-07 – Escalate Overdue High-Priority Ticket

The diagram also contains:

- System boundary
- Actor associations
- `<<include>>` relationship
- `<<extend>>` relationship

## Use-Case Flow Specification

### UC-01 — Log Maintenance Ticket

The use-case flow describes how a Hostel Resident reports a maintenance issue.

### Preconditions

- The Hostel Resident has access to the system.
- The resident is logged into the system.
- The resident has identified a hostel maintenance issue to report.

### Postconditions

- A maintenance ticket is created successfully.
- The ticket is assigned a unique ticket ID.
- The ticket is routed to the Maintenance Warden's queue.
- The submitted issue details are stored in the system.

### Main Success Scenario

1. Resident selects the option to report a maintenance issue.
2. System displays the maintenance ticket form.
3. Resident enters the room number and maintenance issue details.
4. Resident selects the issue category and severity.
5. Resident attaches a photo of the issue.
6. Resident submits the maintenance ticket.
7. System validates the entered ticket information.
8. System creates the maintenance ticket and assigns it a unique ticket ID.
9. System routes the ticket to the Maintenance Warden's queue.
10. System displays a confirmation message with the ticket ID.

### Alternate Flow — Missing Room Number

1. At Step 7, the system detects that the room number is missing.
2. The system displays an error message indicating that the room number is required.
3. The resident enters the missing room number.
4. The system validates the updated information.
5. The flow resumes at Step 8 of the Main Success Scenario.

## Repository Contents

This repository contains the following Lab 1 deliverables:

- `README.md` — Project documentation
- Requirements Table — Functional and Non-Functional Requirements
- UML Use-Case Diagram — System actors, use cases, and relationships
- Use-Case Flow Specification — Main and alternate flows for UC-01
