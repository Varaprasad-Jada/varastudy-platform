# VaraStudy Vault Platform Roadmap

This document tracks the current implementation status and planned improvements for VaraStudy Platform.

The roadmap distinguishes existing functionality from future enhancements. A planned item must not be considered implemented until it has been developed and tested.

## 1. Current Platform Status

The following components and features are part of the current platform implementation.

| Component or Feature | Status |
|---|---|
| Course Groups | Implemented |
| Semesters through Subject Offerings | Implemented |
| Subjects | Implemented |
| Subject Offering relationships | Implemented |
| Study Materials | Implemented |
| Question Papers | Implemented |
| Academic frontend | Implemented |
| Contributor Access Control (v1.1.0) | Implemented with Subject Offering compatibility limitations |
| Administrative Review Queue | Implemented |
| Request Changes workflow | Implemented |
| Static timetable page | Implemented |
| Dynamic timetable management | Not implemented |
| Announcements module | Planned |
| Full Subject Offering-based contributor scope enforcement | Planned |
| Dedicated Reviewer role | Planned |

### Current Access Control Limitation

VaraStudy Vault Access Control v1.1.0 provides contributor restrictions, administrative review, and server-side authorization checks, including supported REST API operations.

However, its current contributor scope logic still contains assumptions from the earlier Semester-based academic structure.

The platform now uses Subject Offerings to connect Subjects with Course Groups and Semesters. Full contributor scope validation against these relationships has not yet been implemented in the current plugin version.

This compatibility work is a priority for the next major plugin update.

## 2. Access Control Plugin — Planned Improvements

The next major Access Control plugin update will focus on Subject Offering compatibility, a dedicated Reviewer role, and improvements to the existing review workflow.

### 2.1 Subject Offering Compatibility

**Priority: High**

The current v1.1.0 implementation still contains assumptions based on the older Subject Semester model and direct resource Semester fields.

The planned update will align contributor scope validation with the current Subject Offering academic model.

Planned work:

- Resolve Course Group and Semester through linked Subject Offering records.
- Validate contributor assignments against the selected Subject Offerings.
- Validate Study Material and Question Paper relationships.
- Ensure each resource's selected Subject matches the Subject connected to every selected Subject Offering.
- Preserve both the direct Subject and Subject Offering relationships on resources.
- Apply consistent validation in the WordPress administration interface, save operations, permission checks, and supported REST API operations.
- Prevent unauthorized access through direct requests or manipulated submission data.
- Ensure contributors cannot bypass academic scope restrictions through crafted requests or modified resource relationships.

The migration must preserve existing academic records, contributor assignments, and supported plugin settings.

### 2.2 Dedicated Reviewer Role

**Priority: High**

Introduce a separate Reviewer role within the existing VaraStudy Vault Access Control plugin.

Planned capabilities:

- Administrators can assign one or more Course Groups to a Reviewer.
- Reviewers can access submissions belonging to their assigned Course Groups.
- Reviewers can approve submissions.
- Reviewers can request changes with review notes.
- Reviewers cannot manage contributors, users, plugin settings, themes, or general site administration.
- Administrators retain full control over the platform and review workflow.

Reviewer access must be enforced through server-side capability and scope checks, not merely by hiding administrative interface elements.

The Reviewer role will be part of the existing Access Control plugin, not a separate plugin.

### 2.3 Review Accountability

**Priority: Medium**

Improve review history and accountability.

Potential improvements:

- Record the Reviewer or Administrator responsible for each review action.
- Record the review action and timestamp.
- Preserve review notes and change-request history.
- Track the review history of individual submissions.
- Handle cases where multiple Reviewers attempt to process the same submission.

### 2.4 Workflow Safeguards

**Priority: Medium**

Strengthen the existing submission lifecycle while preserving current workflow behaviour.

Current behaviours that must be preserved:

- Request Changes returns content to Draft.
- Eligible revised submissions can re-enter the review queue.
- Contributors cannot edit approved or trashed content through normal contributor permissions.
- Administrators retain their existing administrative control.
- Moving an item to Trash remains distinct from requesting changes.

Planned improvements:

- Prevent unauthorized or repeated review actions.
- Ensure trashed content is excluded from normal review operations.
- Handle conflicting review actions safely when multiple Reviewers are introduced.
- Maintain consistent workflow state transitions.
- Ensure contributor and Reviewer permissions remain separate.

### 2.5 Reviewer Assignment and Assignment Management

**Priority: Medium**

Introduce Reviewer assignment management and improve the reliability of existing Contributor and future Reviewer assignments.

Planned areas:

- Allow administrators to assign and remove Course Groups for Reviewers.
- Ensure Reviewers can access only their assigned Course Groups.
- Apply assignment changes immediately.
- Ensure inactive or suspended accounts lose their relevant access.
- Preserve existing Contributor assignments during plugin updates and configuration changes.
- Preserve Reviewer assignments and review history during supported upgrades.

### 2.6 Notifications

**Priority: Later**

Improve communication between administrators, Reviewers, and contributors.

Potential improvements:

- Notify contributors when content is approved.
- Notify contributors when changes are requested.
- Include review notes in change-request notifications.
- Optionally notify administrators or assigned Reviewers when new submissions arrive.
- Avoid unnecessary duplicate notifications for repeated review actions.

### 2.7 Compatibility and Security Testing

Every major Access Control update should include tests for:

- Contributor access to assigned and unassigned Course Groups.
- Contributor access to assigned and unassigned Semesters through Subject Offerings.
- Reviewer access to assigned and unassigned Course Groups.
- Direct administrative URLs and supported REST API requests.
- Invalid or mismatched Subject and Subject Offering relationships.
- Multiple Subject Offering selections on resources.
- Unauthorized edits and crafted submission requests.
- Contributor ownership and editing restrictions.
- Administrator permissions.
- Approval, Request Changes, and Trash workflow behaviour.
- Existing file-protection functionality.
- Configuration migration and preservation of existing assignments.
- Supported WordPress and PHP versions.

Security-sensitive functionality must be tested before release.

## 3. Theme — Planned Improvements

The next VaraStudy Vault theme update will align remaining academic navigation and display logic with the Subject Offering model.

Planned work:

1. Update the Subject breadcrumb fallback to use Subject Offering context instead of relying on the old Subject Semester field.
2. Update the Question Papers archive Semester filter to resolve Semester through Subject Offerings.
3. Update resource-card Semester fallback logic to use the appropriate offering context.
4. Test the academic navigation flow:
   - Course Group
   - Semester
   - Subject
   - Study Materials and Question Papers
5. Test breadcrumb navigation for Subject, Study Material, and Question Paper pages.
6. Verify that the existing Subject Offering navigation continues to work after these changes.

These improvements are intended to align the remaining theme fallback and filtering logic with the current academic data model.

## 4. Future Platform Enhancements

The following features are potential future development areas. They are not part of the currently implemented platform.

### 4.1 Dynamic Timetable Management

The current timetable is a static HTML/CSS page.

A future dynamic timetable module could support:

- Timetable records managed through WordPress.
- Course Group and Semester associations.
- Day and period scheduling.
- Easier timetable updates without manually editing page markup.
- A student-facing timetable generated from stored timetable records.

This would be a separate enhancement to the existing static timetable presentation.

### 4.2 Announcements Module

A future announcements module could provide:

- Administrative announcement publishing.
- Course Group-specific announcements.
- Semester-specific announcements where required.
- Student-facing announcement listings.
- A structured way to manage academic notices through WordPress.

## 5. Development Principles

Future development should follow these principles:

1. Preserve existing academic data and relationships.
2. Maintain compatibility between the theme and Access Control plugin.
3. Enforce permissions on the server side.
4. Avoid unnecessary duplication of academic records.
5. Preserve existing configuration and assignments during upgrades.
6. Test security-sensitive functionality before release.
7. Maintain backward compatibility where practical.
8. Document implemented features separately from planned features.
9. Avoid introducing features that expand the platform beyond its intended academic resource and contributor-management scope without a clear requirement.

## 6. Roadmap Maintenance

This document should be updated when development priorities change or planned features are implemented.

When a feature is completed and tested:

- Update its status in the Current Platform Status table.
- Move relevant implementation details into the appropriate architecture, configuration, or workflow documentation.
- Remove or revise the corresponding planned item.
- Record important release-specific changes.
- Verify that the roadmap remains consistent with the actual theme, plugin, and academic data model.

The roadmap describes development intentions, not guaranteed features or release dates.

---

**Project:** VaraStudy Platform  
**Document:** Development Roadmap  
**Category:** Development
