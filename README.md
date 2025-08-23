# Batch Changes Governance UI

Understand the blast radius and approve large-scale code changes with confidence.  
This repository contains a lightweight prototype of a dedicated Governance Dashboard for Sourcegraph Batch Changes. It's designed to solve the "final-mile" problem of enterprise adoption: providing a single pane of glass for engineering leadership to safely review and approve high-impact, automated changes across thousands of repositories.

---

## The Problem

Batch Changes is an incredibly powerful tool for automating code transformations at scale. However, as the size of these changes grows, the executive approval process becomes a bottleneck. A VP of Engineering needs to understand the full scope and risk of a 10,000-line change without spending hours digging through individual pull requests.

---

## The Solution

This prototype demonstrates a UI that sits on top of the Batch Changes API, providing an executive-friendly view focused on governance:

- **Centralized Dashboard**: See all open Batch Changes that require review in one place.  
- **Blast Radius Summary**: Instantly understand how many repositories and files are affected.  
- **Automated Risk Analysis**: Automatically flag changes that touch sensitive parts of the codebase (e.g., billing, auth, security directories).  
- **Confident Approvals**: A clear, unambiguous interface for approving changes, ensuring accountability and control.

---

## Running the Prototype

This is a self-contained, zero-dependency HTML file. No installation is required.

1. Download `index.html`.  
2. Open it in any modern web browser.  

The application uses embedded mock data that simulates the response from Sourcegraph's enterprise GraphQL API.

