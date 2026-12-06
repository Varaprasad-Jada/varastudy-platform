# VaraStudy Platform Architecture

## 1. Purpose

This document describes the overall architecture of the VaraStudy Platform and explains how its WordPress components work together.

VaraStudy is a free and open-source, self-hosted academic resource and contributor-management platform built with WordPress.

The architecture separates academic content organisation, frontend presentation and contributor access management into independent components.

## 2. Architecture Overview

VaraStudy consists of the following components:

1. WordPress Core
2. Custom Post Type UI (CPT UI)
3. Advanced Custom Fields (ACF)
4. VaraStudy Vault Theme
5. VaraStudy Vault Access Control Plugin

Each component has a separate responsibility.

## 3. Component Responsibilities

### 3.1 WordPress Core

WordPress provides the underlying content management system.

It handles:

- User accounts and authentication.
- Content storage and management.
- Roles and capabilities.
- Administrative interfaces.
- Theme and plugin integration.
- REST API infrastructure.

### 3.2 Custom Post Type UI

CPT UI is used to register and manage the academic custom post types and taxonomy.

The platform uses:

- `subjects`
- `subject-offerings`
- `study-materials`
- `question-papers`
- `timetable`

It also provides the `course_group` taxonomy.

CPT UI is a separate WordPress plugin and is not bundled into the VaraStudy Vault theme.

### 3.3 Advanced Custom Fields

ACF provides the custom fields used to store academic information and relationships.

It manages fields such as:

- Subject code and description.
- Subject Offering relationships.
- Course Group and Semester information.
- Study Material details.
- Question Paper details.

ACF is a separate WordPress plugin and is not bundled into the theme.

### 3.4 VaraStudy Vault Theme

The VaraStudy Vault theme provides the academic frontend.

Its responsibilities include:

- Displaying academic course groups.
- Presenting semester-based subject navigation.
- Displaying subject information.
- Displaying Study Materials and Question Papers.
- Using Subject Offering context for academic navigation.
- Providing the current static timetable presentation.

The theme is responsible for presentation and frontend navigation, not contributor permission management.

Repository:

https://github.com/Varaprasad-Jada/varastudy-vault

### 3.5 VaraStudy Vault Access Control Plugin

The Access Control plugin independently manages contributor access and editorial review.

Its responsibilities include:

- Configuring academic post types and field names.
- Restricting contributors to assigned academic scopes.
- Managing contributor submissions.
- Providing an administrative Review Queue.
- Allowing administrators to approve submissions.
- Allowing administrators to request changes.
- Applying server-side permission checks, including REST API access checks.

The plugin is designed to work independently of the VaraStudy Vault theme.

Repository:

https://github.com/Varaprasad-Jada/varastudy-vault-access-control

## 4. High-Level Architecture

```text
                 WordPress Core
                       |
          +------------+------------+
          |            |            |
        CPT UI         ACF       User System
          |            |            |
          +------------+------------+
                       |
              Academic Content
                       |
          +------------+------------+
          |                         |
          v                         v
  VaraStudy Vault Theme     Access Control Plugin
          |                         |
          v                         v
   Academic Frontend       Contributor Restrictions
                                    |
                                    v
                              Review Queue
                                    |
                                    v
                           Administrative Review
```

This diagram represents component responsibilities and integration at a high level.

## 5. Academic Content Flow

The academic content structure follows this relationship:

**Course Group → Subject Offering → Subject → Learning Resources**

Subject Offerings connect reusable Subject records to specific Course Groups and Semesters.

Study Materials and Question Papers maintain both Subject and Subject Offering relationships.

The VaraStudy Vault theme uses these relationships to present academic content in the appropriate context.

For the detailed entity relationships and ACF fields, refer to:

`docs/architecture/academic-data-model.md`

## 6. Contributor Submission and Review Flow

The Access Control plugin provides a controlled content submission workflow.

The current workflow is:

1. An administrator configures the academic structure.
2. An administrator assigns contributors to permitted academic scopes.
3. Contributors create or submit content within their permitted scope.
4. Submitted content enters the administrative Review Queue.
5. The administrator reviews the submission.
6. The administrator can approve the submission or request changes.
7. When changes are requested, the content returns to Draft with a review note.
8. Approved content can be published.

The current plugin does not provide a separate Reviewer role. Review permissions are handled by administrators.

A dedicated Reviewer role with assigned Course Group restrictions is planned for a future plugin update.

## 7. Component Independence

The theme and Access Control plugin are maintained as separate WordPress components.

### Theme independence

The theme handles academic presentation and frontend templates.

It does not provide the contributor access-control workflow.

### Plugin independence

The Access Control plugin handles contributor restrictions and editorial review.

It does not depend on the VaraStudy Vault theme being active.

The plugin uses configurable post types, taxonomy and custom-field names to support different WordPress configurations.

### Shared academic structure

Although the theme and plugin have different responsibilities, both operate on the same underlying WordPress academic content structure.

CPT UI and ACF provide the content types, taxonomy and custom fields used by the platform.

## 8. Current Implementation Scope

| Component or Feature | Current status |
|---|---|
| WordPress content management | Implemented |
| Academic custom post types | Configured |
| Course Group taxonomy | Configured |
| ACF academic field groups | Configured |
| Subject Offering model | Implemented |
| Academic frontend | Implemented |
| Study Materials | Implemented |
| Question Papers | Implemented |
| Contributor Access Control | Implemented |
| Administrative Review Queue | Implemented |
| Static timetable display | Implemented |
| Dynamic timetable management | Not implemented |
| Announcements | Planned |
| Dedicated Reviewer role | Planned |
| Complete Subject Offering-based plugin scope migration | Planned |

## 9. Technology Stack

- WordPress
- PHP
- HTML
- CSS
- JavaScript
- Custom WordPress theme
- Custom WordPress plugin
- Custom Post Type UI
- Advanced Custom Fields

## 10. Design Principles

The VaraStudy architecture follows these principles:

1. Separate frontend presentation from access-control logic.
2. Maintain independent theme and plugin repositories.
3. Reuse academic records through the Subject Offering model.
4. Use server-side permission checks for access restrictions.
5. Keep external WordPress dependencies clearly identified.
6. Avoid claiming features that have not been implemented.
7. Maintain the platform as a modular and adaptable WordPress solution.

## 11. Project Repositories

- VaraStudy Platform Documentation: https://github.com/Varaprasad-Jada/varastudy-platform
- VaraStudy Vault Theme: https://github.com/Varaprasad-Jada/varastudy-vault
- VaraStudy Vault Access Control Plugin: https://github.com/Varaprasad-Jada/varastudy-vault-access-control

---

**Project:** VaraStudy Platform  
**Document:** Platform Architecture  
**Category:** Architecture
