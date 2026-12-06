# VaraStudy Platform

**A free and open-source academic resource and contributor-management platform built with WordPress.**

VaraStudy brings academic content organisation and controlled contributor submissions together. It is designed to help educational institutions organise course-related learning resources and manage how contributors submit content for review.

## Overview

VaraStudy is built as a set of WordPress components that work together:

- **Academic frontend:** Organises and displays courses, semesters, subjects and academic resources.
- **Contributor management:** Restricts contributors to their assigned academic scope.
- **Editorial review:** Allows administrators to review submitted content before publication.

The platform is self-hosted and can be adapted to an institution's academic structure.

## Platform Components

### 1. VaraStudy Vault Theme

The custom WordPress theme provides the academic frontend and templates for displaying structured academic content.

Repository: [VaraStudy Vault](https://github.com/Varaprasad-Jada/varastudy-vault)

### 2. VaraStudy Vault Access Control

An independent WordPress plugin that provides contributor scope restrictions and an administrative review workflow.

Key capabilities include:

- Configure subject and resource post types.
- Configure course group taxonomy and academic field names.
- Restrict contributors by assigned course groups and semesters.
- Manage submissions through an administrative Review Queue.
- Request changes to submitted content.
- Apply server-side permission checks, including REST API access checks.

Repository: [VaraStudy Vault Access Control](https://github.com/Varaprasad-Jada/varastudy-vault-access-control)

## Academic Structure and Features

### Subject Offering Network

VaraStudy uses a Subject Offering model to connect reusable subject records with specific academic contexts.

A subject can be associated with multiple course groups and semesters through separate offerings, avoiding unnecessary duplicate subject records.

Each offering provides the academic context for its associated study materials and question papers.

This structure supports:

- Reusing a subject across different courses or semesters.
- Maintaining separate academic offerings for the same subject.
- Associating learning resources with the correct offering.
- Retrieving resources using their academic context.

### Timetable

VaraStudy includes a timetable display built using HTML and CSS within a WordPress page.

The current implementation provides a static timetable layout. It is not a dynamic timetable management system.

Changes to the schedule require manual updates to the page content or code.

### Announcements

An announcements feature is planned for a future release. It is not currently implemented.

## Feature Implementation Status

| Feature | Status |
|---|---|
| Course and semester organisation | Implemented |
| Subject management | Implemented |
| Subject Offering Network | Implemented |
| Study Materials | Implemented |
| Question Papers | Implemented |
| Contributor Access Control | Implemented |
| Administrative Review Queue | Implemented |
| Timetable display (static HTML/CSS) | Implemented |
| Announcements | Planned |

## Current Platform Scope

VaraStudy currently focuses on academic resource organisation, subject offerings, timetable presentation and controlled contributor submissions.

It is not a complete college ERP or a dynamic timetable scheduling system.

## How the Platform Works

1. Administrators configure the academic structure.
2. Academic resources are organised by course, semester and subject.
3. Contributors receive access to their assigned academic scope.
4. Contributors submit their content.
5. Administrators review submissions and decide whether to approve them or request changes.
6. Approved content can be published for its intended audience.

## Technology

- WordPress
- PHP
- Custom WordPress theme
- Custom WordPress plugin
- Custom Post Type UI (CPT UI)
- Advanced Custom Fields (ACF)

CPT UI and ACF are used for the academic content structure and custom fields. They are separate WordPress dependencies and are not bundled into the theme.

## Installation and Setup

VaraStudy requires a WordPress installation and configuration of its academic content structure.

The general setup involves:

1. Install WordPress on your hosting environment.
2. Install and configure CPT UI.
3. Create the required academic post types and taxonomy.
4. Install and configure ACF fields.
5. Install and activate the VaraStudy Vault theme.
6. Install and configure the VaraStudy Vault Access Control plugin.
7. Configure contributor assignments and review permissions.
8. Add academic content and test the workflows.

Detailed installation documentation will be maintained in this repository.

## Who Is It For?

VaraStudy is intended for educational institutions and academic communities that need a self-hosted way to organise learning resources and manage contributor submissions.

## What VaraStudy Is Not

VaraStudy is an academic resource and contributor-management platform. It is not a complete college ERP or student information system. It does not claim to replace systems for admissions, fees, attendance, examinations or other institutional administration.

## Open Source

VaraStudy is developed as free and open-source software. Its components have their own licensing terms; refer to the respective repositories for licence details.

Self-hosting does not eliminate infrastructure and maintenance costs. Hosting, configuration, backups, security and ongoing maintenance remain the responsibility of the site owner.

## Setup and Support

Installation documentation is intended to support independent setup.

Limited setup and troubleshooting assistance may be available by prior scheduling and subject to availability. Immediate or unlimited technical support is not guaranteed.

## Project Links

- [VaraStudy Vault Theme](https://github.com/Varaprasad-Jada/varastudy-vault)
- [VaraStudy Vault Access Control Plugin](https://github.com/Varaprasad-Jada/varastudy-vault-access-control)

---

**VaraStudy Platform**  
Created by Vara Prasad Jada  
[GitHub Profile](https://github.com/Varaprasad-Jada)
