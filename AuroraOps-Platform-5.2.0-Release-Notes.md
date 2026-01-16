## ℹ️ About this guide

I created this Release Notes document for a fictional software platform, **AuroraOps Platform**, to demonstrate my ability to write clear, structured, and user‑focused technical documentation for software version releases. This document is _not_ based on a real product. It is based on a fictional system and sample version details, while showcasing standard best practices for release notes documentation.

This guide summarizes new features, enhancements, resolved issues, known issues, and hotfixes included in a sample software release. It presents technical updates in a concise, easy‑to‑navigate format designed to support administrators, developers, and stakeholders who need to understand what is changing in the system.

To achieve this, I focused on:

- Applying industry best practices for release‑notes documentation, including clear categorization, consistent terminology, and version‑specific organization.

- Providing concise, high‑impact summaries that communicate improvements without overwhelming the reader.

- Ensuring readability and quick scanning through tables, structured sections, and standardized labels.

- Demonstrating technical breadth in areas such as feature descriptions, bug‑resolution summaries, performance improvements, and known‑issue communication.


***

# Table of Contents
1. [AuroraOps Platform 5.2.0 Overview](#auroraOps-platform-5.2.0-overview)
2. [Target audience](#target-audience)
2. [New Features & Enhancements](#new-features--enhancements)
3. [Resolved Issues](#resolved-issues)
4. [Known Issues](#known-issues)
5. [Hotfixed Included Since Previous Release](#hotfixes-included-since-previous-release)
6. [Additional Notes](#additional-notes)

---

<h1 id="auroraOps-platform-5.2.0-overview">📄 AuroraOps Platform 5.2.0 Overview</h1> 

**Release Version:** 5.2.0  
**Release Date:** February 1, 2026

Welcome to the release of AuroraOps Platform 5.2.0. This document summarizes the new features, product enhancements, resolved issues, and known issues in **AuroraOps Platform 5.2.0**. It includes updates in the initial AuroraOps Platform 5.0.0 release, in addition to enhancements in subsequent hotfix rollup (HFR) releases, up to AuroraOps 5.2.0.

For questions or support, contact the AuroraOps Support Team at *support@auroraops.com*.

---

<h1 id="target-audience">🎯 Target audience</h1>

This document is intended for customers and partners who need to understand what’s new or improved in the AuroraOps Platform 5.2.0 release.

---

<h1 id="new-features--enhancements">🚀 New Features & Enhancements </h1> 

## 1. New Sign-In Flow

Along with new graphics, the system sign-in page features a new flow that supports multiple authentication methods. 

When an employee enters their user name, the system presents a screen appropriate to the configured authentication method:

- DB or LDAP authentication: Password screen
- LDAP/SSO with Trusted Login: WFO portal
- SAML: IdP sign-in screen

---

## 2. Limit Concurrent User Sessions

You can now limit the number of concurrent sessions for each user. You can limit the number of IP addresses per user and/or the number of sessions a user can have per IP address. In mobile deployments, the service provider can set the user limits for each tenant.

---

## 3. New Authentication Configuration Guide

To consolidate authentication information, a new _Authentication Configuration Guide_ has been developed. This guide replaces the _SAML_, _OpenID Connect_, and _Active Directory Validation Tool_ guides.

---

## 4. Support for Multiple Certificate Authorities

Multiple certificate authorities are now supported in the system. It is no longer required to have the same root certificate authority certificates deployed on system servers.

---

## 5. Unified Logging

This release includes the unification of log retention and the management of the logging levels centrally across all sub-systems. To support unified logging, the Recorded Sessions logger was updated to be consistent with other loggers.

This utility enables users to: 

- Download files and folders from one or more servers from the same navigation place.
- Troubleshoot issues by listing lists common problematic use cases, and grouping all log and configuration files in to a single place.
- Change the log settings of a component across one or more servers at one time.
- Update the latest version of this utility across all servers in a single click.

---

## 6. API Rate Limiting Controls 

Administrators can now configure tenant-level API rate limits from the AuroraOps Admin Console.

Administrators can now:

- Set per-minute and burst limits 
- Monitor API throttling events  
- Export rate-limit logs for compliance reviews  

---

## 7. SSO Role Mapping 

AuroraOps now supports mapping SAML or OIDC attributes to AuroraOps user roles during login.

This includes:

- Allows auto-provisioning of users into groups  
- Reduces manual onboarding steps  
- Supports Okta, Azure AD, and Ping Identity  

---

<h1 id="resolved-issues">🛠 Resolved Issues </h1>

| Issue ID | Description | Resolution |
|----------|-------------|------------|
| AO-1923 | Workflow editor did not display step-level error messages during validation. | Updated validation engine to surface full error messages in UI. |
| AO-2044 | API key rotation logs displayed incorrect timestamps. | Corrected timestamp serialization and applied timezone normalization. |
| AO-2157 | Users with read-only permissions could see "Edit" on Job Schedules. | Updated UI permission checks to properly hide edit actions. |
| AO-2199 | High memory usage on the Notification Service during bulk event processing. | Optimized memory allocation and added queue backpressure handling. |

---

<h1 id="known-issues">⚠️ Known Issues </h1>


## 1. Delayed Webhook Delivery Under High Load
Under very high throughput, webhook dispatch may experience a delay of up to 45 seconds.  
**Workaround:** Enable auto-retry in the Notification Settings page.

---

## 2. Inaccurate CPU Metric Spikes on the Monitoring Dashboard
Some tenants may see intermittent CPU spikes due to metrics sampling drift.  
**Status:** Fix planned for version 4.7.1 (hotfix scheduled).

---

## 3. Incomplete Auto-Generated API Documentation for Custom Connectors
Descriptions for custom connector schemas may generate without sample payloads.  
**Workaround:** Refer to the Connector Developer Guide for sample schema definitions.

---

<h1 id="hotfixes-included-since-previous-release">🔧 Hotfixes Included Since Previous Release </h1>

| Hotfix ID | Release Date | Affected Version(s) | Description | Status |
|-----------|--------------|---------------------|-------------|--------|
| HF‑4.6.12‑1 | Feb 3, 2026 | 4.6.12 | Resolved a deadlock in the event-processing engine affecting high-throughput tenants. | Included |
| HF‑4.6.11‑2 | Jan 27, 2026 | 4.6.10–4.6.11 | Fixed an issue where scheduled jobs did not trigger after a scheduler service restart. | Included |
| HF‑4.6.10‑1 | Jan 20, 2026 | 4.6.10 | Addressed a memory leak in the monitoring collector service. | Included |

---

<h1 id="additional-notes">📚 Additional Notes </h1>

## Deprecations

- The Legacy File Importer API (`/v1/import`) will be deprecated in version **5.3.0**.  

- The Classic Admin Panel will enter deprecation in version **5.4**.

---

## Upgrade Considerations

- A service restart is required for tenants using the Workflow Orchestrator.  

- API clients must refresh OAuth tokens after upgrading to support new rate-limit headers.

---
