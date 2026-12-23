# Smart Email Management Automation

An automated email management system built using **n8n** and **Gmail**. It automatically categorizes incoming emails based on their subject keywords and applies the corresponding Gmail labels.

## Project Overview

Managing multiple incoming emails manually can be time-consuming. This workflow automates email organization by identifying keywords in email subjects and assigning appropriate Gmail labels.

## Features

- Automatically detects newly received emails.
- Categorizes emails using subject-based rules.
- Applies Gmail labels automatically.
- Routes unmatched emails to a fallback category.

## Technology Stack

- n8n – Workflow Automation
- Gmail – Email Management
- Gmail Trigger – New Email Detection
- Switch Node – Email Categorization
- Gmail Node – Label Management

## Email Categories

| Category | Matching Keyword / Rule | Gmail Label |
|---|---|---|
| Job Emails | Job | Job Emails |
| Personal Emails | personal | Personal Emails |
| Important Emails | Urgent | Important Emails |
| Other Emails | Fallback | Other Emails |

## Workflow Process

1. Gmail Trigger monitors incoming emails.
2. The Switch node checks the email subject.
3. Emails are routed based on matching rules.
4. Gmail automatically applies the corresponding label.
5. Unmatched emails are categorized under Other Emails.

## Setup

1. Import the JSON workflow into n8n.
2. Configure Gmail OAuth2 credentials.
3. Create the four Gmail labels.
4. Verify the Switch node routing rules.
5. Configure the Gmail Trigger.
6. Publish and activate the workflow.

## Project Status

**Completed and Tested**

All four email categories have been tested successfully.

## Author

**Senthamil Bharathi K**

[GitHub](https://github.com/Senthamilbharathi12k) | [Portfolio](https://sb-profile.vercel.app/)
