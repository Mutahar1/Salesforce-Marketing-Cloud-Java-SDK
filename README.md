# Salesforce Marketing Cloud Java SDK (FuelSDK-Java)

## Tech Stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)
![Salesforce](https://img.shields.io/badge/Salesforce-00A1E0?style=for-the-badge&logo=salesforce&logoColor=white)
![API](https://img.shields.io/badge/REST%20%26%20SOAP-4CAF50?style=for-the-badge)
![OAuth2](https://img.shields.io/badge/OAuth2-3C3C3D?style=for-the-badge)
![MIT License](https://img.shields.io/badge/License-BSD--3--Clause-blue?style=for-the-badge)


## Overview
The **Salesforce Marketing Cloud Java SDK** (FuelSDK-Java) is a Java client library that allows developers to easily interact with Salesforce Marketing Cloud APIs using native Java objects and simplified service methods. It supports both SOAP and REST APIs, automatically handles access tokens, and exposes common Marketing Cloud operations through Java abstractions. :contentReference[oaicite:1]{index=1}

This SDK makes it easier to integrate Java applications with Marketing Cloud services like data extensions, sends, campaigns, and tracking without manually handling low-level API details. :contentReference[oaicite:2]{index=2}

## Problems Addressed
Before this SDK, developers often faced challenges such as:

- Manually managing OAuth2 access tokens for API calls.
- Handling Marketing Cloud SOAP and REST APIs separately.
- Parsing raw API responses and managing complex data structures in Java.
- Lack of a unified Java interface for common Marketing Cloud features.

FuelSDK-Java solves these by providing a unified API surface and encapsulating common patterns. :contentReference[oaicite:3]{index=3}

## Solutions Offered
FuelSDK-Java simplifies the developer experience with:

- **Automatic token acquisition and refreshes** for Marketing Cloud OAuth2 authentication. :contentReference[oaicite:4]{index=4}
- **Unified SOAP + REST session support** so you can use both APIs in one workflow. :contentReference[oaicite:5]{index=5}
- **Java native representations** of common Marketing Cloud objects. :contentReference[oaicite:6]{index=6}
- **Pass-through access** to complete REST and SOAP APIs when advanced operations are needed. :contentReference[oaicite:7]{index=7}
- **Convenience methods** for common features like data extension queries. :contentReference[oaicite:8]{index=8}

## Key Features
- Auto-handling of **Marketing Cloud access tokens**. :contentReference[oaicite:9]{index=9}
- Both **REST and SOAP API support in a single session**. :contentReference[oaicite:10]{index=10}
- Simplified object interfaces for core business entities. :contentReference[oaicite:11]{index=11}
- Support for Marketing Cloud features like data extensions, sends, tracking, etc. :contentReference[oaicite:12]{index=12}

## Installation

---

## Using a JAR Directly

You can also download the JAR file for version **1.6.0** and include it manually:

- `fuelsdk-1.6.0.jar`
- `fuelsdk-1.6.0-sources.jar`
- `fuelsdk-1.6.0-javadoc.jar`

*(Available via Maven repositories such as JitPack or Jarcasting)*

---

## Configuration

To authenticate with **Salesforce Marketing Cloud**, you need a valid **Client ID** and **Client Secret** from the Marketing Cloud App Center.

Create a `fuelsdk.properties` file inside your source resources directory:

```properties
clientId=<CLIENT_ID>
clientSecret=<CLIENT_SECRET>
authEndpoint=<AUTH_TENANT_ENDPOINT>
soapEndpoint=<SOAP_ENDPOINT>
endpoint=<REST_ENDPOINT>
useOAuth2Authentication=true
accountId=<TARGET_ACCOUNT_ID>
