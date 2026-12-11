# VaraStudy Platform
 
**A free, open-source, self-hosted academic resource and contributor-management platform built on WordPress.**
 
[![Platform](https://img.shields.io/badge/platform-WordPress-21759B)](https://wordpress.org/)
[![Docs License](https://img.shields.io/badge/docs-CC%20BY%204.0-lightgrey)](LICENSE)
[![Theme License](https://img.shields.io/badge/theme-GPL--2.0--or--later-blue)](https://github.com/Varaprasad-Jada/varastudy-vault)
[![Plugin License](https://img.shields.io/badge/plugin-GPL--3.0--or--later-blue)](https://github.com/Varaprasad-Jada/varastudy-vault-access-control)
 
VaraStudy helps educational institutions and academic communities organise course-related learning resources and control how contributors submit content for review.
 
> [!IMPORTANT]
> Access Control plugin **v1.1.0** does not yet fully enforce contributor scope against the current Subject Offering model. Review this [compatibility limitation](#compatibility-limitation) before relying on it for access control.
 
## Table of Contents
 
- [Overview](#overview)
- [Components](#components)
- [Academic Model](#academic-model)
- [Content Workflow](#content-workflow)
- [Feature Status](#feature-status)
- [Technology Stack](#technology-stack)
- [Installation](#installation)
- [Scope](#scope)
- [Documentation](#documentation)
- [Support](#support)
- [License](#license)
 
## Overview
 
VaraStudy consists of independent WordPress components that work together to provide:
 
- **Academic frontend:** Course groups, semesters, subjects, and academic resources in a structured layout.
- **Contributor management:** Access restrictions based on configured academic assignments.
- **Editorial review:** Administrator review of submitted content before publication.
 
The platform is self-hosted and can be adapted to an institution's academic structure.
 
## Components
 
| Component | Role | Repository |
|---|---|---|
| **VaraStudy Vault** | Custom theme for the academic frontend | [varastudy-vault](https://github.com/Varaprasad-Jada/varastudy-vault) |
| **VaraStudy Vault Access Control** | Plugin for contributor restrictions and review | [varastudy-vault-access-control](https://github.com/Varaprasad-Jada/varastudy-vault-access-control) |
 
### VaraStudy Vault Theme
 
The theme handles frontend presentation only. It does not provide access control.
 
- Course Group and Semester-based navigation
- Subject and academic resource display
- Navigation using Subject Offering context
- Static timetable presentation
 
### VaraStudy Vault Access Control Plugin
 
The plugin is independently configurable and does not require the VaraStudy Vault theme. Version 1.1.0 provides:
 
- Configurable subject and resource post types
- Configurable Course Group taxonomy and academic field names
- Contributor assignments by Course Group and Semester
- An administrative Review Queue with approval and change requests
- Submission filtering by content type, Course Group, Semester, Subject, and Contributor
- Server-side permission checks, including supported REST API access checks
- Optional protection for supported uploaded files through server configuration
 
#### Compatibility Limitation
 
Version 1.1.0 still contains assumptions from the earlier Semester-based academic structure. Contributor scope enforcement has not been fully migrated to the Subject Offering model, so do not assume that every academic relationship is validated. Full Subject Offering-based validation is planned for a future update.
 
Review is performed by administrators. A separate Reviewer role is not available in this version.
 
## Academic Model
 
### Subject Offerings
 
A **Subject Offering** connects a reusable Subject to a specific academic context:
 
```text
Subject Offering = Subject + Course Group + Semester
```
 
One Subject can serve multiple Course Groups or Semesters through separate offerings, without duplicating the Subject record. Subject Offerings are relationship records, not separate student-facing Subjects.
 
Study Materials and Question Papers each maintain a direct Subject relationship and one or more Subject Offering relationships.
 
### Resource Types
 
**Study Materials** can include:
 
- Resource Category (Theory, Lab, or Skill) and applicable resource type
- Unit, Lesson, or Experiment
- PDF files and external links
- Learning Objectives, Quick Revision, and Practice Questions
 
**Question Papers** include:
 
- Exam Type
- Academic Year
- Question Paper PDF
 
A Question Paper takes its Semester context from the linked Subject Offering, not from a separate field.
 
## Content Workflow
 
```mermaid
flowchart TD
    A[Administrator configures academic structure] --> B[Subjects linked through Subject Offerings]
    B --> C[Administrator assigns contributors]
    C --> D[Contributor submits content]
    D --> E{Administrator review}
    E -->|Changes requested| D
    E -->|Approved| F[Content can be published]
```
 
Contributor submissions are subject to the permissions enforced by the current plugin version, including the [limitation](#compatibility-limitation) described above.
 
## Feature Status
 
| Feature | Status |
|---|---|
| Course Group organisation | ✅ Implemented |
| Subject management | ✅ Implemented |
| Subject Offering model | ✅ Implemented |
| Study Materials | ✅ Implemented |
| Question Papers | ✅ Implemented |
| Academic frontend | ✅ Implemented |
| Administrative Review Queue | ✅ Implemented |
| Static timetable display | ✅ Implemented |
| Contributor Access Control (v1.1.0) | ⚠️ Implemented with limitations |
| Subject Offering-based contributor scope enforcement | 🗓️ Planned |
| Dedicated Reviewer role | 🗓️ Planned |
| Announcements | 🗓️ Planned |
| Dynamic timetable management | ❌ Not implemented |
 
The timetable is built with HTML and CSS within a WordPress page. Schedule changes require manual edits to the page content or code.
 
## Technology Stack
 
- **Core:** WordPress, PHP, HTML, CSS, JavaScript
- **Custom components:** VaraStudy Vault theme and Access Control plugin
- **External dependencies:** Custom Post Type UI (CPT UI) and Advanced Custom Fields (ACF)
 
CPT UI and ACF register the content types, taxonomy, fields, and relationships. They must be installed separately and are not bundled with the theme.
 
## Installation
 
**Prerequisite:** A working WordPress installation.
 
1. Install and configure CPT UI.
2. Register the required academic post types and Course Group taxonomy.
3. Install ACF and configure the fields and relationships.
4. Install and activate the VaraStudy Vault theme.
5. Install and configure the Access Control plugin.
6. Configure contributor assignments and test the access restrictions.
7. Add academic content and test the frontend and review workflows.
 
See the [documentation](docs/README.md) for detailed configuration instructions.
 
## Scope
 
VaraStudy focuses on academic resource organisation and contributor-submitted content. It is **not** a college ERP or student information system, and does not replace systems for:
 
- Admissions
- Fee management
- Attendance management
- Examination administration
- Student records and institutional administration
- Dynamic timetable scheduling
 
## Documentation
 
Start with the [Documentation Index](docs/README.md), which covers:
 
- Platform architecture and academic data model
- CPT UI and ACF configuration
- Installation and setup
- Content, submission, and review workflows
- Development roadmap
 
## Support
 
The documentation is intended to support independent installation and configuration. Limited setup and troubleshooting assistance may be available by prior scheduling. Immediate or unlimited support is not guaranteed.
 
## License
 
Each repository is licensed separately:
 
| Repository | License |
|---|---|
| [Platform Documentation](https://github.com/Varaprasad-Jada/varastudy-platform) | [CC BY 4.0](LICENSE) |
| [VaraStudy Vault Theme](https://github.com/Varaprasad-Jada/varastudy-vault) | GPL-2.0-or-later |
| [Access Control Plugin](https://github.com/Varaprasad-Jada/varastudy-vault-access-control) | GPL-3.0-or-later |
 
The documentation license applies only to the original documentation in the platform repository. It does not replace or modify the theme or plugin licenses.
 
---
 
Created and maintained by [Vara Prasad Jada](https://github.com/Varaprasad-Jada)
 
