# VaraStudy Platform

**A free and open-source, self-hosted academic resource and contributor-management platform built with WordPress.**

VaraStudy brings academic content organisation, frontend presentation, and controlled contributor submissions together. It is designed to help educational institutions organise course-related learning resources and manage how contributors submit content for review.

## Overview

VaraStudy is built as a set of independent WordPress components that work together:

- **Academic frontend:** Organises and displays course groups, semesters, subjects, and academic resources.
- **Contributor management:** Provides contributor access restrictions based on configured academic assignments.
- **Editorial review:** Allows administrators to review submitted content before publication.

The platform is self-hosted and can be adapted to an institution's academic structure.

## Platform Components

### 1. VaraStudy Vault Theme

The custom WordPress theme provides the academic frontend and templates for displaying structured academic content.

Its responsibilities include:

- Presenting Course Groups and Semester-based navigation.
- Displaying Subjects and their academic resources.
- Using Subject Offering context for academic navigation.
- Providing the current static timetable presentation.

The theme handles frontend presentation and does not provide contributor access-control functionality.

Repository: [VaraStudy Vault](https://github.com/Varaprasad-Jada/varastudy-vault)

### 2. VaraStudy Vault Access Control

An independent WordPress plugin that provides contributor access restrictions and an administrative review workflow.

Key capabilities in version 1.1.0 include:

- Configuring subject and resource post types.
- Configuring Course Group taxonomy and academic field names.
- Configuring contributor Course Group and Semester assignments.
- Managing contributor submissions through an administrative Review Queue.
- Filtering submissions by content type, Course Group, Semester, Subject, and Contributor.
- Approving submissions and requesting changes.
- Applying server-side permission checks, including supported REST API access checks.
- Optionally protecting supported uploaded files through server configuration.

**Current compatibility limitation:** Version 1.1.0 still contains assumptions from the earlier Semester-based academic structure. Its contributor scope enforcement has not yet been fully migrated to the current Subject Offering model. Full Subject Offering-based validation is planned for a future plugin update.

The current review workflow is administrator-based. A separate Reviewer role is not available in version 1.1.0.

Repository: [VaraStudy Vault Access Control](https://github.com/Varaprasad-Jada/varastudy-vault-access-control)

## Academic Structure and Features

### Subject Offering Model

VaraStudy uses a Subject Offering model to connect reusable Subject records with specific academic contexts.

A Subject Offering connects:

- An existing Subject.
- A Course Group.
- A Semester.

The same Subject can be associated with different Course Groups or Semesters through separate Subject Offering records, avoiding unnecessary duplicate Subject records.

Study Materials and Question Papers maintain both a direct Subject relationship and one or more Subject Offering relationships.

This structure supports:

- Reusing Subjects across academic contexts.
- Maintaining separate offerings for different Course Groups and Semesters.
- Associating resources with their applicable academic offerings.
- Retrieving resources using their academic context.

Subject Offering records provide the Course Group and Semester context. They are relationship records, not separate student-facing Subjects.

### Study Materials

The platform supports structured Study Materials associated with Subjects and Subject Offerings.

Resource information can include:

- Resource Category: Theory, Lab, or Skill.
- Applicable resource type.
- Unit, Lesson, or Experiment.
- PDF files and external resource links.
- Learning Objectives.
- Quick Revision.
- Practice Questions.

### Question Papers

The platform supports Question Papers associated with Subjects and Subject Offerings.

Question Paper information includes:

- Exam Type.
- Question Paper PDF.
- Academic Year.

The Semester context is obtained from the linked Subject Offering rather than a separate Semester field on the Question Paper.

### Timetable

VaraStudy includes a timetable display built using HTML and CSS within a WordPress page.

The current implementation provides a static timetable layout. It is not a dynamic timetable management system.

Changes to the schedule require manual updates to the page content or code.

### Announcements

An announcements feature is planned for a future release. It is not currently implemented.

## Feature Implementation Status

| Feature | Status |
|---|---|
| Course Group organisation | Implemented |
| Subject management | Implemented |
| Subject Offering model | Implemented |
| Study Materials | Implemented |
| Question Papers | Implemented |
| Academic frontend | Implemented |
| Contributor Access Control (v1.1.0) | Implemented with Subject Offering compatibility limitations |
| Administrative Review Queue | Implemented |
| Static timetable display | Implemented |
| Dynamic timetable management | Not implemented |
| Full Subject Offering-based contributor scope enforcement | Planned |
| Dedicated Reviewer role | Planned |
| Announcements | Planned |

## Current Platform Scope

VaraStudy currently focuses on:

- Academic resource organisation.
- Subject and Subject Offering relationships.
- Course Group and Semester-based academic navigation.
- Contributor access restrictions.
- Administrative content review.
- Static timetable presentation.

It is not a complete college ERP, student information system, or dynamic timetable scheduling system.

## How the Platform Works

The general academic content and review workflow is:

1. Administrators configure the academic structure.
2. Subjects are connected to Course Groups and Semesters through Subject Offerings.
3. Academic resources are associated with their Subjects and applicable Subject Offerings.
4. Administrators configure contributor assignments through the Access Control plugin.
5. Contributors submit eligible content under the permissions enforced by the current plugin implementation.
6. Administrators review submissions through the Review Queue.
7. Administrators approve submissions or request changes.
8. Approved content can be published for its intended audience.

**Access-control qualification:** The current plugin version provides contributor restrictions and server-side checks, but full enforcement against the current Subject Offering model remains planned work. Do not assume that every current academic relationship is already validated by contributor scope checks.

## Technology

- WordPress
- PHP
- HTML
- CSS
- JavaScript
- Custom WordPress theme
- Custom WordPress plugin
- Custom Post Type UI (CPT UI)
- Advanced Custom Fields (ACF)

CPT UI and ACF are external WordPress dependencies used for registering academic content types, taxonomy, custom fields, and relationships.

They are separate plugins and are not bundled into the VaraStudy Vault theme.

The Access Control plugin is independently configurable and does not require the VaraStudy Vault theme to be active.

## Installation and Setup

VaraStudy requires a working WordPress installation and configuration of its academic content structure.

The general setup involves:

1. Install WordPress on the hosting environment.
2. Install and configure CPT UI.
3. Register the required academic post types and Course Group taxonomy.
4. Install and configure ACF fields and relationships.
5. Install and activate the VaraStudy Vault theme.
6. Install and configure the VaraStudy Vault Access Control plugin.
7. Configure contributor assignments and test the current access restrictions.
8. Add academic content and test the frontend and review workflows.

The current plugin version must be evaluated with its documented Subject Offering compatibility limitation before relying on it for contributor scope enforcement.

A separate Reviewer role is not available in the current version.

Refer to the installation documentation for detailed configuration instructions.

## Who Is It For?

VaraStudy is intended for educational institutions and academic communities that need a self-hosted way to organise learning resources and manage contributor submissions.

It can be adapted to different academic structures through its WordPress content types, taxonomy, custom fields, and configurable plugin settings.

## What VaraStudy Is Not

VaraStudy is an academic resource and contributor-management platform.

It is not a complete college ERP or student information system.

It does not claim to replace systems for:

- Admissions.
- Fee management.
- Attendance management.
- Examination administration.
- Student records and institutional administration.
- Dynamic timetable scheduling.

## Open Source and Licensing

VaraStudy is developed as free and open-source software.

Its components have separate licensing terms:

- VaraStudy Vault theme: GPL-2.0-or-later.
- VaraStudy Vault Access Control plugin: GPL-3.0-or-later.

Refer to the individual repositories for their licence files and distribution terms.

Self-hosting does not eliminate infrastructure and maintenance costs. Hosting, domain registration, configuration, backups, security, updates, and ongoing maintenance remain the responsibility of the site owner.

## Setup and Support

The platform documentation is intended to support independent installation and configuration.

Limited setup and troubleshooting assistance may be available by prior scheduling and subject to availability.

Immediate or unlimited technical support is not guaranteed.

## Documentation

The documentation repository contains information about:

- Platform architecture.
- Academic data model.
- CPT UI configuration.
- ACF field configuration.
- Installation and setup.
- Academic content workflow.
- Contributor submission and review workflow.
- Development roadmap.

Start with the [Documentation Index](docs/README.md).

## Project Repositories

- [VaraStudy Platform Documentation](https://github.com/Varaprasad-Jada/varastudy-platform)
- [VaraStudy Vault Theme](https://github.com/Varaprasad-Jada/varastudy-vault)
- [VaraStudy Vault Access Control Plugin](https://github.com/Varaprasad-Jada/varastudy-vault-access-control)

---

**VaraStudy Platform**

Created by Vara Prasad Jada

[GitHub Profile](https://github.com/Varaprasad-Jada)
