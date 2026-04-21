from ds_python_interpreter import ds_python_interpreter

srs_content = """# SRS · Office Inventory Dashboard · v1.2

> **Software Requirements Specification** — structured per **ISO/IEC/IEEE 29148:2018**.
> Prepared for the development of a centralized office supply management system for Group 4.

---

## § 01 · Introduction

### 1.1 · Purpose
The purpose of this document is to define the functional and non-functional requirements for the **Office Inventory Dashboard**. It serves as the primary technical specification for developers, testers, and business analysts to ensure the system addresses manual inventory inefficiencies and operational leakage.

### 1.2 · Scope of the Product
- **Product name:** Office Centralized Inventory Dashboard.
- **What the product will do:** The system provides a responsive web platform for submitting digital supply requests, real-time stock tracking, automated administrative workflows, and live reporting.
- **What the product will NOT do:** Phase 1 excludes vendor procurement integration, AI-based demand prediction, and external supplier APIs.
- **Benefits / goals:** Reduce operational leakage, eliminate manual approval bottlenecks, and provide real-time visibility into stock levels through digital transformation.
- **Applicability:** Internal organizational use for employees and the Administrative Officer (Inventory Controller).

### 1.3 · Definitions, Acronyms, Abbreviations
| Term | Meaning |
|---|---|
| SRS | Software Requirements Specification |
| RBAC | Role-Based Access Control |
| PDF | Portable Document Format (for stock record exports) |
| ISO/IEC/IEEE 29148:2018 | International standard for requirements engineering |

### 1.4 · References
1. ISO/IEC/IEEE 29148:2018 · Systems and software engineering — Requirements engineering.

### 1.5 · Overview of this Document
This document outlines the high-level project goals, specific functional features—including new PDF export and live reporting capabilities—and the verification criteria required for final acceptance.

---

## § 02 · Overall Description

### 2.1 · Product Perspective
This system is a centralized replacement for fragmented manual processes (emails, verbal approvals, spreadsheets). It is a standalone web application that interfaces with an organizational database.

- **User interfaces:** Fully responsive web dashboard (Mobile, Tablet, Desktop).
- **Software interfaces:** React.js/Vue.js (Frontend), Node.js/Express or Django (Backend), PostgreSQL/MySQL (Database).
- **Communication interfaces:** HTTP/REST protocols with secure cloud hosting (AWS/Azure/GCP).

### 2.2 · Product Functions
- **Digital Request Submission:** Employees submit forms for stationery, snacks, and other office supplies.
- **Administrative Control:** Review, verify, and approve/reject requests with feedback.
- **Inventory Automation:** Real-time stock level monitoring and automatic deduction upon approval.
- **Live Reporting:** A real-time link/tab for monitoring staff inputs and client suggestions.
- **Data Export:** Capability to generate and download stock record files in PDF format.
- **Real-time Alerts:** Pop-up notifications for new orders and status updates.

### 2.3 · User Characteristics
| User Class | Description | Expertise | Frequency |
|---|---|---|---|
| **Employee** | Requests supplies and tracks status to avoid work delays. | Novice | As needed |
| **Admin (SELISE)** | Administrative Officer managing 30-50 daily requests and forecasting. | Expert | Daily |

### 2.4 · Constraints
- **Responsiveness:** Must utilize adaptive grid layouts for mobile compatibility.
- **Concurrency:** Must prevent race conditions where multiple admins attempt to approve the last remaining stock item simultaneously.
- **UI Standard:** Must follow the defined color-coding (Green: Approved, Red: Rejected, Yellow: Pending).

---

## § 03 · Specific Requirements

### 3.1 · External Interface Requirements

#### 3.1.1 · User Interfaces
- **Pop-up Notifications:** The system shall display instant toast notifications/pop-ups when a new order is placed or a request status changes.
- **Reporting Tab:** A dedicated navigation link for "Live Reports" showing real-time staff and client input data.
- **Dashboard Layout:** Card-based layout for users; table view with action buttons for admins.

### 3.2 · Functional Requirements

#### FR-01 · Request Management
- **Description:** Users submit requests for items with auto-filled personal details.
- **Inputs:** Item Name, Quantity, Purpose, Urgency Level.
- **Postconditions:** Status is logged as "Pending" and a notification is sent to the Admin.

#### FR-02 · PDF Stock Export
- **Description:** The system shall provide a feature to download the current inventory status as a formatted PDF file.
- **Outputs:** PDF document containing item names, current stock levels, and last update timestamps.

#### FR-03 · Live Report Feed
- **Description:** A live interface (tab) that aggregates real-time inputs from staff (requests) and clients (suggestions).
- **Processing:** Data must refresh automatically or via a lightweight pull mechanism without page reload.

#### FR-04 · Notification System
- **Description:** Display visual pop-ups for critical events.
- **Events:** New order placed, Request Approved, Request Rejected, Low Stock Alert.

### 3.3 · Non-Functional Requirements

#### 3.3.1 · Performance Requirements
- **Latency:** Pop-up notifications shall appear within 2s p95 of the triggering event.
- **Throughput:** System must handle up to 50 concurrent request submissions without degradation.

#### 3.3.3 · Security Requirements
- **Authentication:** Role-based access control (RBAC). Only Admins may access the "Inventory" and "Reports" tabs or download PDF records.

---

## § 04 · Verification

| Req ID | Verification Method | Acceptance Criterion |
|---|---|---|
| FR-01 | Test | Request submission creates a "Pending" record in the Admin dashboard. |
| FR-02 | Demonstration | Clicking "Download PDF" generates a readable file with current stock data. |
| FR-03 | Inspection | The "Live Report" tab reflects a new staff input within 5 seconds. |
| FR-04 | Demonstration | A pop-up notification is visible on the Admin screen when a test order is placed. |

---

## § 05 · Appendices

### A. Analysis Models
- **Process Flow:** Employee Submission → Pop-up Notification → Admin Action → Stock Deduction → Live Report Update.

### B. Glossary
- *Sonam* Persona name for the Inventory Controller; also refers to specific office notepad branding.
- **Live Report:** A dynamic dashboard view of raw inputs prior to formal processing or archiving.

---

## Changelog
- `v1.2` · Added PDF Export, Live Reporting Tab, and Pop-up Notifications · 2026-04-21
