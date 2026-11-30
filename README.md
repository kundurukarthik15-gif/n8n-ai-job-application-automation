# AI-Powered Job Application Automation Using n8n

## Overview

This project automates parts of the job application process using n8n workflow automation and multiple API integrations.

The workflow searches for relevant job opportunities, processes job information, discovers company email addresses, retrieves a resume PDF from Google Drive, and sends application emails through Gmail.

## Features

- Automated LinkedIn job listing discovery using Apify.
- Job filtering based on job title and location.
- Company email discovery using Snov.io API.
- Google Drive integration to retrieve a PDF resume.
- Automated application emails using Gmail.
- Conditional workflow handling when email addresses are unavailable.

## Technologies Used

- n8n
- Apify
- Snov.io API
- Google Drive
- Gmail
- JavaScript
- REST APIs

## Workflow

1. Search for relevant job opportunities.
2. Process and limit job results.
3. Search for company email addresses.
4. Check whether an email address is available.
5. Retrieve the resume PDF from Google Drive.
6. Send an application email with the resume attached.

## Project Structure

- `workflow/` – Sanitized n8n workflow export.
- `screenshots/` – Workflow screenshots.
- `docs/` – Setup and configuration instructions.

## Setup

1. Import the sanitized workflow JSON into n8n.
2. Configure your own Apify credentials.
3. Configure your Snov.io API credentials.
4. Connect your Google Drive account.
5. Connect your Gmail account.
6. Update the job search parameters.
7. Test the workflow before enabling automation.

## Security

Never commit API keys, access tokens, OAuth credentials, personal resumes, or private applicant information.

## Author

Kunduru Karthik

Full Stack Developer | Python Developer | Data Science Student

[LinkedIn](https://www.linkedin.com/in/karthik-kunduru-517836332/)

[GitHub](https://github.com/kundurukarthik15-gif)
