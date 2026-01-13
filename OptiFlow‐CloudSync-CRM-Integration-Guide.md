## ℹ️ About this guide

I created this guide for a **fictional integration scenario** between two sample platforms—**OptiFlow** and **CloudSync CRM**—to demonstrate my ability to write clear, structured, and user-focused technical documentation for complex system integrations. This guide is _not_ based on a real product. It uses generic names and data types while showcasing best practices.

The guide provides step-by-step instructions for configuring authentication, enabling event feeds, and validating API connectivity. It organizes tasks into logical workflows and includes conceptual context, so readers understand *why* each step matters.

To achieve this, I focused on:

- Applying industry best practices for integration guides, including prerequisites, workflows, and validation steps.
- Ensuring accessibility through descriptive alt text and logical navigation.
- Demonstrating technical depth with OAuth configuration, permission sets, and API testing.

***

# Table of Contents

- [Introduction to the OptiFlow-CloudSync CRM Integration](#introduction-to-the-optiflow-cloudsync-crm-integration)
- [Integration Overview](#integration-overview)
- [Data Retrieval](#data-retrieval)
- [Customer Onboarding](#customer-onboarding)
- [CloudSync CRM Setup](#cloudsync-crm-setup)

---

# Introduction to the OptiFlow-CloudSync CRM Integration

In the Optiflow–CloudSync integration, CloudSync pushes events to Optiflow, enabling operational teams to access the following data directly in Optiflow dashboards:

- **Customer Interaction Metrics (CIM):** Provides details about customer engagement across channels.

- **Support Ticket Trends (STT):** Supplies historical data about ticket volumes and resolution times (used for forecasting and resource planning).

- **Live Session Monitoring (LSM):** Provides real-time visibility into active chat or video sessions (used for operational dashboards).

**Topics:**

- [Integration overview](#integration-overview)
- [Integration channels and installation](#integration-channels-and-installation)
- [Integration method](#integration-method)
- [Integration feeds](#integration-feeds)
- [Customer onboarding](#customer-onboarding)


## Integration overview

---

![Optiflow–CloudSync integration data flow](https://raw.githubusercontent.com/LizMarlowe-byte/Tech-writing-portfolio/main/Images/Optiflow_CloudSync_Integration_flow.png "Optiflow–CloudSync integration data flow")

---

|Step|Source        |Destination|Description|
|:---|:-------------|:----------|:----------
|1   |Push Topics, Change Data Capture, and User Data|CloudSync CRM Adapter|CloudSync CRM pushes new events (Push Topics, Change Data Capture (CDC), or User Data) to the CloudSync CRM Adapter in the Optiflow system. The CloudSync CRM Adapter in Optiflow Cloud receives these events and checks to make sure all statuses, groups, and user IDs are recognized. If any IDs are _not_ mapped, the adapter calls the required Rest API to retrieve the correct mappings.|
|2   |CloudSync CRM Adapter|Data Processor|The CloudSync CRM Adapter in Optiflow Cloud gathers events for the historical data and posts the data to the Data Processor for aggregation.|
|3   |CloudSync CRM Adapter|Live Session Monitoring (LSM) API|The CloudSync Adapter posts real-time session monitoring directly to the Live Session Monitoring (LSM) API as the data is received.|
|4    |Data Processor|Support Ticket Trends (STT) API|The Data Processor aggregates ticket trends (e.g., 15-minute intervals) and posts to the Support Ticket Trends (STT) API.|
|5    |Data Processor|Customer Interaction Metrics (CIM)|The Data Processor aggregates interaction metrics (e.g., daily intervals) and posts to the Customer Interaction Metrics (CIM) API.|


---

## Integration channels and installation

This integration supports users of **CloudSync Service Hub**, utilizing **Chat Sessions**, **Video Support**, and **Support Ticket** channels. The real-time monitoring feed leverages CloudSync’s **Omnichannel presence** to display active sessions in Optiflow dashboards.

> The Optiflow–CloudSync integration uses the available **CloudSync API suite** and does **not** require installing any packages in your CloudSync environment. Some minor setup in CloudSync is required to provide authentication and populate the APIs with the required data.

## Integration method

The Optiflow–CloudSync integration uses a **push method**, where data is pushed to Optiflow by CloudSync. _No data is sent from Optiflow back to CloudSync_.

Within CloudSync, the objects from which data is pushed for the integration include:

- **ChatSession object**
- **SupportTicket object**
- **VideoSession object**
- **UserPresence object**

Optiflow also requests updates for mapping purposes to ensure usernames, statuses, and groups remain synchronized for ease of use and setup.

## Integration feeds

The three types of feeds available in the Optiflow–CloudSync integration include:

- **Customer Interaction Metrics (CIM):** Provides details about customer engagement across channels.
- **Support Ticket Trends (STT):** Supplies historical data about ticket volumes and resolution times (used for forecasting and resource planning).
- **Live Session Monitoring (LSM):** Provides real-time visibility into active chat or video sessions (used for operational dashboards).

Configure the relevant adapters in Optiflow to receive the feeds you want:

|CloudSync → Optiflow Feed            |Optiflow Adapter (generic) |Purpose                                |
|:------------------------------------|:-----------------------------|:-----------------------------------|
|Customer Interaction Metrics (CIM)   |CIM Adapter                 |Historical interaction analytics       |
|Support Ticket Trends (STT)           |STT Adapter                 |Ticket volume and resolution insights  |
|Live Session Monitoring (LSM)         |LSM Adapter                 |Real-time session visibility           |


## Customer Onboarding

Most setup is performed by Optiflow, but customers must complete **CloudSync admin configuration** to enable authentication and event delivery:

| Step | Responsible | Name                    | Description                                                                  |
|------|-------------|-------------------------|------------------------------------------------------------------------------|
| 1    | Optiflow    | Internal Authentication | Optiflow configures secure adapter access to the customer Optiflow tenant.   |
| 2    | Customer    | CloudSync Setup         | Customer enables CDC/Push Topics and configures authentication.              |
| 3    | Optiflow    | Deploy Optiflow Adapter | Optiflow enables the adapter and sets parameters for required data feeds.    |


## CloudSync CRM Setup

### Workflow: Set up access flow

**Before you begin**: Obtain a **public certificate** (e.g., `optiflow-integration.crt`) from Optiflow.

**Workflow:**
1. [Enable Change Data Capture (CDC)](#enable-change-data-capture-cdc) for relevant objects (Chat, Video, Support Tickets).
2. [Create a user and service account](#create-a-user-and-service-account) used for system-to-system authentication.
3. [Create a permission set](#workflow-create-a-permission-set) granting access to Push Topics and CDC objects.
4. [Assign permission set to user](#assign-permission-set-to-user).
5. [Create a connected app](#create-a-connected-app) for secure OAuth-based communication.
6. [Configure connected app policies](#configure-connected-app-policies) including **Client Credentials Flow**.
7. [Generate a consumer key](#generate-a-consumer-key) for API access.
8. [Validate the integration configurations](#validate-the-integration-configurations) with Postman.

---

### Enable Change Data Capture (CDC)

**Steps:**
1. In CloudSync **Setup**, search for **Change Data Capture**.
2. Move relevant entities to **Selected Entities**, such as:
   - **ChatSession**
   - **VideoSession**
   - **SupportTicket**
3. **Save** your selections.

---

### Create a user and service account

Create an integration **User** and link it to a **service account** used by the Connected App.

**Steps:**
1. In **Setup**, go to **Users** → **New User**.
2. Complete required fields: Last Name, Alias, Email, Username, Nickname.
3. Choose a **User License** appropriate for integrations (e.g., *CloudSync API Integration*).
4. Set **Profile** to a minimal, API-only profile.
5. **Save** and verify the email address.

---

### Workflow: Create a permission set

Grant access to Push Topics and CDC objects used by the integration.

#### Create a new permission set
1. In **Setup**, search **Permission Sets** → **New**.
2. Define:
   - **Label**: `Optiflow Integration Permission Set`
   - **API Name**: `Optiflow_Integration_Permission_Set`
   - **License**: choose an API-appropriate option.
3. **Save**.

#### Set permissions for push topics
Enable **Read** and **Create** permissions for Push Topics.

#### Set permissions for chat sessions
Enable **Read** and **View All** for ChatSession objects.

#### Set permissions for support tickets
Enable **Read** and **View All** for SupportTicket objects.

#### Set system permissions
Enable:
- Customize Application
- Modify Metadata Through Metadata API Functions
- Manage Custom Permissions
- View Roles and Roles Hierarchy
- View Setup and Configuration

---

### Assign permission set to user
Assign the permission set to the integration user.

---

### Create a connected app
Create a Connected App for OAuth-based communication.

- Enable OAuth Settings
- Callback URL: `https://example.com/callback`
- Upload certificate: `optiflow-integration.crt`
- Add OAuth scopes: `api`, `refresh_token, offline_access`
- Enable Client Credentials Flow

---

### Configure connected app policies
Set **Permitted Users** to **Admin approved users are pre-authorized** and configure **Run As** for the integration user.

---

### Generate a consumer key
Copy the **Consumer Key** from the Connected App for API access.

---

### Validate the integration configurations
Use Postman to validate OAuth and event delivery.

- Endpoint for sandbox: `https://test.cloudsynccrm.com/services/oauth2/token`
- Endpoint for production: `https://login.cloudsynccrm.com/services/oauth2/token`

Variables:
- `grant_type`: `urn:ietf:params:oauth:grant-type:jwt-bearer`
- `userID`: `<integration username>`
- `consumerKey`: `<Connected App consumer key>`

Expect **HTTP 200** on success.




## OLD CONTENT





# Optiflow–CloudSync CRM Integration Overview

The **Optiflow–CloudSync CRM integration** supplies **Customer Interaction Metrics (CIM)**, **Support Ticket Trends (STT)**, and **Live Session Monitoring (LSM)** data from the CloudSync CRM system to your Optiflow tenant.  

This integration supports users of **CloudSync Service Hub**, utilizing **Chat Sessions**, **Video Support**, and **Support Ticket** channels. The real-time monitoring feed leverages CloudSync’s **Omnichannel presence** to display active sessions in Optiflow dashboards.


## Integration Method

The Optiflow–CloudSync integration uses a **push method**, where data is pushed to Optiflow by CloudSync. No data is sent from Optiflow back to CloudSync.

Within CloudSync, the objects from which data is pushed for the integration include:

- **ChatSession object**
- **SupportTicket object**
- **VideoSession object**
- **UserPresence object**

Optiflow also requests updates for mapping purposes to ensure usernames, statuses, and groups remain synchronized for ease of use and setup.

## Integration feeds

The three types of feeds available in the Optiflow–CloudSync integration include:

- **Customer Interaction Metrics (CIM):** Provides details about customer engagement across channels.
- **Support Ticket Trends (STT):** Supplies historical data about ticket volumes and resolution times (used for forecasting and resource planning).
- **Live Session Monitoring (LSM):** Provides real-time visibility into active chat or video sessions (used for operational dashboards).

The **CloudSync Adapter** runs on the Optiflow Cloud and supplies all three feeds to your Optiflow tenant.  

## Adapter configuration

Configure the relevant adapters in Optiflow to receive the feeds you need:

| CloudSync → Optiflow Feed       | Optiflow Adapter (generic)       | Purpose                                  |
|---------------------------------|-----------------------------------|------------------------------------------|
| Customer Interaction Metrics (CIM) | Generic CIM Adapter              | Historical interaction analytics         |
| Support Ticket Trends (STT)        | Generic STT Adapter              | Ticket volume and resolution insights    |
| Live Session Monitoring (LSM)      | Generic LSM Adapter              | Real-time session visibility             |

---

## Optiflow–CloudSync CRM Data Retrieval

CloudSync pushes events (CDC and Push Topics) to the Optiflow Adapter. The adapter may make **read-only REST API calls** back to CloudSync to synchronize user, presence status, and group names so the Optiflow UI shows friendly labels rather than numeric IDs.

**Event sources used by the integration:**
- **Change Data Capture (CDC)** for Video and Chat sessions
- **Push Topics** for Support Tickets and User Presence

**High-level data flow:**
1. **CloudSync** emits new events (CDC/Push Topics) and the **Optiflow Adapter** receives them; if unmapped IDs are detected, the adapter calls CloudSync REST APIs to fetch users, presence statuses, and groups.
2. The **Optiflow Adapter** batches historical events and posts them to the **Optiflow Data Processor**.
3. Real-time session monitoring is posted directly to the **Optiflow LSM API**.
4. The **Data Processor** aggregates **ticket trends** (e.g., 15-minute intervals) and posts to the **Optiflow STT API**.
5. The **Data Processor** aggregates **interaction metrics** (e.g., daily intervals) and posts to the **Optiflow CIM API**.

---

## Customer Onboarding

Most setup is performed by Optiflow, but customers must complete **CloudSync admin configuration** to enable authentication and event delivery:

| Step | Responsible | Name                      | Description                                                                 |
|------|-------------|---------------------------|-----------------------------------------------------------------------------|
| 1    | Optiflow    | Internal Authentication   | Optiflow configures secure adapter access to the customer Optiflow tenant. |
| 2    | Customer    | CloudSync Setup           | Customer enables CDC/Push Topics and configures authentication.            |
| 3    | Optiflow    | Deploy Optiflow Adapter   | Optiflow enables the adapter and sets parameters for required data feeds.  |

---

## CloudSync CRM Setup

### Workflow: Set up access flow

**Before you begin**: Obtain a **public certificate** (e.g., `optiflow-integration.crt`) from Optiflow.

**Workflow:**
1. [Enable Change Data Capture (CDC)](#enable-change-data-capture-cdc) for relevant objects (Chat, Video, Support Tickets).
2. [Create a user and service account](#create-a-user-and-service-account) used for system-to-system authentication.
3. [Create a permission set](#workflow-create-a-permission-set) granting access to Push Topics and CDC objects.
4. [Assign permission set to user](#assign-permission-set-to-user).
5. [Create a connected app](#create-a-connected-app) for secure OAuth-based communication.
6. [Configure connected app policies](#configure-connected-app-policies) including **Client Credentials Flow**.
7. [Generate a consumer key](#generate-a-consumer-key) for API access.
8. [Validate the integration configurations](#validate-the-integration-configurations) with Postman.

---

### Enable Change Data Capture (CDC)

**Steps:**
1. In CloudSync **Setup**, search for **Change Data Capture**.
2. Move relevant entities to **Selected Entities**, such as:
   - **ChatSession**
   - **VideoSession**
   - **SupportTicket**
3. **Save** your selections.

---

### Create a user and service account

Create an integration **User** and link it to a **service account** used by the Connected App.

**Steps:**
1. In **Setup**, go to **Users** → **New User**.
2. Complete required fields: Last Name, Alias, Email, Username, Nickname.
3. Choose a **User License** appropriate for integrations (e.g., *CloudSync API Integration*).
4. Set **Profile** to a minimal, API-only profile.
5. **Save** and verify the email address.

---

### Workflow: Create a permission set

Grant access to Push Topics and CDC objects used by the integration.

#### Create a new permission set
1. In **Setup**, search **Permission Sets** → **New**.
2. Define:
   - **Label**: `Optiflow Integration Permission Set`
   - **API Name**: `Optiflow_Integration_Permission_Set`
   - **License**: choose an API-appropriate option.
3. **Save**.

#### Set permissions for push topics
Enable **Read** and **Create** permissions for Push Topics.

#### Set permissions for chat sessions
Enable **Read** and **View All** for ChatSession objects.

#### Set permissions for support tickets
Enable **Read** and **View All** for SupportTicket objects.

#### Set system permissions
Enable:
- Customize Application
- Modify Metadata Through Metadata API Functions
- Manage Custom Permissions
- View Roles and Roles Hierarchy
- View Setup and Configuration

---

### Assign permission set to user
Assign the permission set to the integration user.

---

### Create a connected app
Create a Connected App for OAuth-based communication.

- Enable OAuth Settings
- Callback URL: `https://example.com/callback`
- Upload certificate: `optiflow-integration.crt`
- Add OAuth scopes: `api`, `refresh_token, offline_access`
- Enable Client Credentials Flow

---

### Configure connected app policies
Set **Permitted Users** to **Admin approved users are pre-authorized** and configure **Run As** for the integration user.

---

### Generate a consumer key
Copy the **Consumer Key** from the Connected App for API access.

---

### Validate the integration configurations
Use Postman to validate OAuth and event delivery.

- Endpoint for sandbox: `https://test.cloudsynccrm.com/services/oauth2/token`
- Endpoint for production: `https://login.cloudsynccrm.com/services/oauth2/token`

Variables:
- `grant_type`: `urn:ietf:params:oauth:grant-type:jwt-bearer`
- `userID`: `<integration username>`
- `consumerKey`: `<Connected App consumer key>`

Expect **HTTP 200** on success.

---

**Notes:**
- Replace placeholders with values appropriate to your demo environment.
