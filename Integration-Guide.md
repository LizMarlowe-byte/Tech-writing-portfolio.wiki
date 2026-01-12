
# Example WFM–Salesforce Integration Guide (Sanitized)

**Revision date:** January 12, 2026

> **Purpose**: This sample guide is a sanitized version of an integration document. It removes proprietary names, internal notices, and product-specific adapter details while preserving the structure and steps using generic placeholders. Use it in a tech writing portfolio to demonstrate process clarity and integration know‑how.

---

## Contents
- [Introduction](#introduction)
- [Integration Overview](#integration-overview)
- [Data Retrieval](#data-retrieval)
- [Customer Onboarding](#customer-onboarding)
- [Customer Salesforce Setup](#customer-salesforce-setup)
  - [Workflow: Set up access flow](#workflow-set-up-access-flow)
  - [Enable Change Data Capture (CDC)](#enable-change-data-capture-cdc)
  - [Create a user and service account](#create-a-user-and-service-account)
  - [Workflow: Create a permission set](#workflow-create-a-permission-set)
    - [Create a new permission set](#create-a-new-permission-set)
    - [Set permissions for push topics](#set-permissions-for-push-topics)
    - [Set permissions for chat transcripts](#set-permissions-for-chat-transcripts)
    - [Set permissions for cases](#set-permissions-for-cases)
    - [Set system permissions](#set-system-permissions)
  - [Assign permission set to user](#assign-permission-set-to-user)
  - [Create a connected app](#create-a-connected-app)
  - [Configure connected app policies](#configure-connected-app-policies)
  - [Generate a consumer key](#generate-a-consumer-key)
  - [Validate the integration configurations](#validate-the-integration-configurations)

---

## Introduction

The **Example Workforce Management (WFM) Platform** integrates with **Salesforce Service Cloud** to supply queue performance, agent performance, and real‑time agent presence to the WFM tenant. This guide describes a **push‑based** integration pattern using standard Salesforce APIs and admin configuration—**no managed packages are required**.

---

## Integration Overview

- Supported Salesforce channels: **Voice**, **Chat**, and **Case** (via Service Cloud and Omnichannel presence).
- Integration method: **Salesforce pushes events** to an **Example WFM Adapter** hosted by the WFM provider. The WFM system does **not** push data back to Salesforce.
- Salesforce objects in scope (examples):
  - Agent Work
  - Case
  - Voice Call
  - Chat Transcript
  - User Presence

**Feeds provided to WFM (examples):**

| Salesforce → WFM Feed | WFM Adapter (generic)              | Purpose                            |
|-----------------------|------------------------------------|------------------------------------|
| Real‑time Presence    | WFM Presence API                   | Real‑time agent status             |
| Queue Performance     | WFM Queue Metrics API              | Historical queue/task KPIs         |
| Agent Performance     | WFM Agent Metrics API              | Historical agent KPIs              |

> Configure the relevant adapters/endpoints in your WFM tenant to receive the feeds you need.

---

## Data Retrieval

Salesforce pushes events (CDC and Push Topics) to the WFM Adapter. The adapter may make **read‑only REST API calls** back to Salesforce to synchronize user, presence status, and group names so the WFM UI shows friendly labels rather than numeric IDs.

**Event sources used by the integration:**
- **Change Data Capture (CDC)** for Voice and Chat channels
- **Push Topics** for Case and User Presence

**High‑level data flow (example):**
1. **Salesforce** emits new events (CDC/Push Topics) and the **WFM Adapter** receives them; if unmapped IDs are detected, the adapter calls Salesforce REST APIs to fetch users, presence statuses, and groups.
2. The **WFM Adapter** batches historical events and posts them to the **WFM Data Processor**.
3. Real‑time presence is posted directly to the **WFM Presence API**.
4. The **Data Processor** aggregates **queue metrics** (e.g., 15‑minute intervals) and posts to the **WFM Queue Metrics API**.
5. The **Data Processor** aggregates **agent metrics** (e.g., daily intervals) and posts to the **WFM Agent Metrics API**.

---

## Customer Onboarding

Most setup is performed by the WFM provider, but customers must complete **Salesforce admin configuration** to enable authentication and event delivery:

| Step | Responsible | Name                      | Description                                                                 |
|------|-------------|---------------------------|-----------------------------------------------------------------------------|
| 1    | Provider    | Internal Authentication   | Provider configures secure adapter access to the customer WFM tenant.       |
| 2    | Customer    | Salesforce Setup          | Customer enables CDC/Push Topics and configures authentication.             |
| 3    | Provider    | Deploy WFM Adapter        | Provider enables the adapter and sets parameters for required data feeds.    |

---

## Customer Salesforce Setup

### Workflow: Set up access flow

**Before you begin**: Obtain a **public certificate** (e.g., `wfm-integration.crt`) from your WFM provider.

**Workflow:**
1. [Enable Change Data Capture (CDC)](#enable-change-data-capture-cdc) for relevant objects (Chat, Voice, Case) if historical metrics are in scope.
2. [Create a user and service account](#create-a-user-and-service-account) used for system‑to‑system authentication.
3. [Create a permission set](#workflow-create-a-permission-set) granting access to Push Topics and CDC objects.
4. [Assign permission set to user](#assign-permission-set-to-user).
5. [Create a connected app](#create-a-connected-app) for secure OAuth‑based communication.
6. [Configure connected app policies](#configure-connected-app-policies) including **Client Credentials Flow**.
7. [Generate a consumer key](#generate-a-consumer-key) for API access.
8. [Validate the integration configurations](#validate-the-integration-configurations) with Postman.

---

### Enable Change Data Capture (CDC)

**Prerequisite**: Salesforce admin access.

**Steps:**
1. In Salesforce **Setup**, search for **Change Data Capture**.
2. On the **Change Data Capture** page, move relevant entities to **Selected Entities**, such as:
   - **LiveChatTranscript** (Chat Transcript)
   - **VoiceCall** (Voice)
   - **Case** (Case)
3. **Save** your selections.

> Select only the entities you need for your integration scope.

---

### Create a user and service account

Create an integration **User** and link it to a **service account** used by the Connected App.

**Steps:**
1. In **Setup**, go to **Users** → **New User**.
2. Complete required fields (examples): Last Name, Alias, Email (verification required), Username (used by the integration), Nickname.
3. Choose a **User License** appropriate for integrations (e.g., *Salesforce Integration*).
4. Set **Profile** to a minimal, API‑only profile (e.g., *Minimum Access – API Only Integrations*).
5. **Save** and verify the email address.

---

### Workflow: Create a permission set

Grant access to Push Topics and CDC objects used by the integration.

#### Create a new permission set
1. In **Setup**, search **Permission Sets** → **New**.
2. Define:
   - **Label**: e.g., `WFM Integration Permission Set`
   - **API Name**: e.g., `WFM_Integration_Permission_Set`
   - **License**: choose an API‑appropriate option (e.g., *Salesforce API Integration*).
3. **Save**.

#### Set permissions for push topics
1. Open the new **Permission Set** → **Object Settings** → **Push Topics** → **Edit**.
2. Under **Object Permissions**, enable **Read** and **Create** → **Save**.

#### Set permissions for chat transcripts
1. In **Object Settings**, select **Chat Transcripts** → **Edit**.
2. Enable **Read** and **View All**.
3. Under **Field Permissions**, enable **Read Access** for all fields → **Save**.

#### Set permissions for cases
1. In **Object Settings**, select **Cases** → **Edit**.
2. Enable **Read** and **View All**.
3. Under **Field Permissions**, enable **Read Access** for all fields → **Save**.

#### Set system permissions
1. In the **Permission Set Overview**, open **System Permissions** → **Edit**.
2. Enable (examples):
   - **Customize Application**
   - **Modify Metadata Through Metadata API Functions**
   - **Manage Custom Permissions**
   - **View Roles and Roles Hierarchy**
   - **View Setup and Configuration**
3. **Save**.

---

### Assign permission set to user
1. In the **Permission Set** page, select **Manage Assignments** → **Add Assignment**.
2. Search for the integration **User** you created → select → **Next**.
3. Set an expiration (optional) → **Assign** → **Done**.

---

### Create a connected app

Create a Connected App used for OAuth‑based communication with the WFM Adapter.

1. In **Setup**, open **App Manager** → **New Connected App** → **Continue**.
2. Under **Basic Information**, provide:
   - **Connected App Name**
   - **API Name**
   - **Contact Email** (for verification)
3. Under **API (Enable OAuth Settings)**:
   - Check **Enable OAuth Settings**.
   - Set **Callback URL** to a placeholder (e.g., `https://example.com/callback`).
   - **Use digital signatures** and upload the certificate (e.g., `wfm-integration.crt`).
   - Add OAuth scopes (examples): **api**, **refresh_token, offline_access**.
   - Enable security options (examples): **Require PKCE**, **Require Secret for Web Server Flow**, **Require Secret for Refresh Token Flow**, **Enable Client Credentials Flow**.
4. **Save** → **Continue**.

---

### Configure connected app policies
1. Open the Connected App → **Manage** → **Edit Policies**.
2. Set **OAuth Policies → Permitted Users** to **Admin approved users are pre‑authorized**.
3. In **Client Credentials Flow → Run As**, select the integration **User**.
4. **Save**.
5. In **Profiles → Manage Profiles**, add **Minimum Access – API Only Integration** → **Save**.

---

### Generate a consumer key
1. In **App Manager**, find your Connected App → **View**.
2. Under **API (Enable OAuth Settings)**, select **Manage Consumer Details**.
3. Complete identity verification and **Copy** the **Consumer Key** for later use.

---

### Validate the integration configurations

Use **Postman** (or your API client) to validate OAuth and event delivery.

1. If using a **Salesforce sandbox**, use the endpoint: `https://test.salesforce.com/services/oauth2/token`. For **production**, use: `https://login.salesforce.com/services/oauth2/token`.
2. Set the following variables in your request (examples):
   - `grant_type`: `urn:ietf:params:oauth:grant-type:jwt-bearer`
   - `userID`: `<your integration username>`
   - `consumerKey`: `<your Connected App consumer key>`
   - `salesforceTokenEndpoint`: `<sandbox or production token endpoint>`
3. Send the request and expect **HTTP 200** on success.
4. Share results with your WFM provider to finalize the integration.

---

**Notes**
- Product names, adapter names, and artifacts in this sample are **generic** and safe for public portfolios.
- Replace placeholders (e.g., certificate file name, scope selections) with values appropriate to your demo environment.

