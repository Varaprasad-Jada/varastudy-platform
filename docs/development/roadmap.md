# VaraStudy Vault Platform Roadmap

This document tracks planned improvements and future development areas for VaraStudy Vault.

The roadmap distinguishes existing functionality from planned enhancements. A planned item should not be considered implemented until it has been developed and tested.

## 1. Current Platform Status

The following components are currently implemented:

| Component | Status |
|---|---|
| Course Groups | Implemented |
| Semesters through Subject Offerings | Implemented |
| Subjects | Implemented |
| Subject Offering relationships | Implemented |
| Study Materials | Implemented |
| Question Papers | Implemented |
| Contributor Access Control | Implemented |
| Administrative Review Queue | Implemented |
| Static timetable page | Implemented |
| Dynamic timetable management | Not implemented |
| Announcements module | Planned |
| Dedicated Reviewer role | Planned |

## 2. Access Control Plugin — Planned Improvements

The next major plugin update will focus on compatibility with the Subject Offering academic model, reviewer permissions, and stronger workflow controls.

### 2.1 Subject Offering Compatibility

**Priority: High**

The current v1.1.0 access-control implementation still contains assumptions based on the older Subject Semester model and direct resource Semester fields.

The planned update will align contributor scope validation with Subject Offerings.

Planned work:

- Resolve Course Group and Semester through the linked Subject Offering.
- Validate contributor assignments against the selected Subject Offering.
- Validate Study Material and Question Paper relationships.
- Ensure the resource's selected Subject matches the Subject connected to its Subject Offering.
- Preserve both the Subject and Subject Offering relationships on resources.
- Apply consistent validation in the WordPress admin interface, save operations, permissions, and supported REST API operations.
- Prevent unauthorized access through direct requests or manipulated submission data.

### 2.2 Dedicated Reviewer Role

**Priority: High**

Introduce a separate Reviewer role within the existing VaraStudy Vault Access Control plugin.

Planned capabilities:

- Administrators can assign one or more Course Groups to a Reviewer.
- Reviewers can access submissions belonging to their assigned Course Groups.
- Reviewers can approve submissions.
- Reviewers can request changes with review notes.
- Reviewers cannot manage contributors, users, plugin settings, themes, or general site administration.
- Administrators retain full control.

Reviewer access must be enforced through server-side capability and scope checks, not merely by hiding interface elements.

### 2.3 Review Accountability

**Priority: Medium**

Improve review history and accountability.

Potential improvements:

- Record the reviewer or administrator responsible for an action.
- Record the review action and timestamp.
- Preserve review notes and change-request history.
- Handle cases where multiple reviewers attempt to process the same submission.

### 2.4 Workflow Safeguards

**Priority: Medium**

Improve the reliability of the submission lifecycle.

Planned areas:

- Ensure requested changes return content to Draft.
- Ensure revised submissions can re-enter the review queue.
- Prevent contributors from editing approved or trashed content through normal contributor permissions.
- Prevent unauthorized or repeated review actions.
- Ensure trashed content is excluded from normal review operations.

### 2.5 Assignment Management

**Priority: Medium**

Improve administration of Reviewer and Contributor assignments.

Planned areas:

- Assign and remove Course Groups.
- Apply assignment changes immediately.
- Ensure inactive or suspended accounts lose the relevant access.
- Preserve existing assignments during plugin updates and configuration changes.

### 2.6 Notifications

**Priority: Later**

Potential notification improvements:

- Notify contributors when content is approved.
- Notify contributors when changes are requested.
- Include review notes in change-request notifications.
- Optionally notify administrators when new submissions arrive.

### 2.7 Compatibility and Security Testing

Every major access-control update should include tests for:

- Contributor access to assigned and unassigned Course Groups.
- Reviewer access to assigned and unassigned Course Groups.
- Direct admin URLs and REST API requests.
- Invalid or mismatched Subject and Subject Offering relationships.
- Unauthorized edits and crafted submission requests.
- Administrator permissions.
- Existing file-protection functionality.
- Supported WordPress and PHP versions.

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

These improvements are intended to preserve compatibility with the updated academic data model.

## 4. Future Platform Enhancements

The following features are potential future development areas. They are not part of the currently implemented platform.

### 4.1 Dynamic Timetable Management

The current timetable is a static HTML/CSS page.

A future dynamic timetable module could support:

- Timetable records managed through WordPress.
- Course Group and Semester associations.
- Day and period scheduling.
- Easier timetable updates without manually editing page markup.

### 4.2 Announcements Module

A future announcements module could provide:

- Administrative announcement publishing.
- Course Group-specific announcements.
- Semester-specific announcements where required.
- Student-facing announcement listings.

## 5. Development Principles

Future development should follow these principles:

1. Preserve existing academic data and relationships.
2. Maintain compatibility between the theme and Access Control plugin.
3. Enforce permissions on the server side.
4. Avoid unnecessary duplication of academic records.
5. Preserve existing configuration and assignments during upgrades.
6. Test security-sensitive functionality before release.
7. Document implemented features separately from planned features.

## 6. Roadmap Maintenance

This document should be updated when development priorities change or planned features are implemented.

When a feature is completed and tested:

- Update its status in the Current Platform Status table.
- Move relevant implementation details into the appropriate architecture, configuration, or workflow documentation.
- Remove or revise the corresponding planned item.
- Record important release-specific changes.

The roadmap describes development intentions, not guarantees or release dates.
