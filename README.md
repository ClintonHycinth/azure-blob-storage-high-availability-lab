## Azure Blob Storage High Availability Lab

## Overview

This lab demonstrates how to configure Azure Blob Storage to support a global public website requiring:

High availability

Anonymous public access

Soft delete protection

Blob versioning

## Architecture Goals

Configure Read-Access Geo-Redundant Storage (RA-GRS)

Enable anonymous blob access

Create public container

Enable soft delete (21 days retention)

Enable blob versioning

## Technologies Used

Microsoft Azure

Azure Storage Account

Azure Blob Storage

## Implementation Steps

Created Storage Account with RA-GRS redundancy

Enabled anonymous blob access

Created public container with blob-level public access

Configured soft delete (21 days)

Enabled blob versioning

Tested file upload and restoration

## Key Learning Outcomes

Understanding high availability in Azure storage

Implementing data protection strategies

Configuring public access securely

Managing blob versioning and recovery
