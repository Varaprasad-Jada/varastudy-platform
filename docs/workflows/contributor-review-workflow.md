# Contributor Review Workflow

This document describes the contributor submission and administrative review process in VaraStudy Vault Access Control.

## 1. Overview

VaraStudy Vault Access Control provides contributor access restrictions and an administrative review workflow for academic content.

The current v1.1.0 workflow uses administrators to review contributor submissions before publication.

A separate Reviewer role is planned for a future update and is not part of the current implementation.

### Current implementation note

Version 1.1.0 was developed around an earlier Semester-based academic structure. The platform now uses Subject Offerings to connect Subjects with Course Groups and Semesters.

Although the plugin provides contributor restrictions and server-side authorization, its current scope logic has not yet been fully migrated to the Subject Offering model.

Therefore, v1.1.0 should not be described as fully enforcing contributor permissions against the current Subject Offering relationships.

## 2. Contributor Access

Administrators configure contributor access through the Access Control plugin.

A contributor's access can be configured using:

- Assigned Course Group(s)
- Assigned Semester(s)
- Contributor account activation status

The plugin restricts contributors to their configured academic scope using its current access-control model.

However, its Semester-related checks still rely on assumptions from the earlier academic structure. Full validation against Subject Offering records is planned for a future plugin update.

The plugin also applies server-side restrictions, including checks for supported REST API operations. These existing restrictions should not be confused with complete Subject Offering compatibility.

## 3. Content Submission

Contributors can submit supported academic content, such as Study Materials and Question Papers, subject to their configured permissions.

The submission process is:

1. Contributor creates academic content.
2. Contributor fills in the required fields and academic relationships.
3. Content is saved for review.
4. An administrator reviews the submission through the Review Queue.

Submission does not automatically grant publication permission.

The academic relationships used by the platform are documented in the [Academic Content Workflow](academic-content-workflow.md).

## 4. Review Queue

Administrators use the Review Queue to manage submitted content.

The queue supports filtering by:

- Content type
- Course Group
- Semester
- Subject
- Contributor

The interface also displays counts for:

- Pending
- Needs Changes
- Approved

These filters help administrators locate and review submissions.

The Review Queue is an administrative review interface in v1.1.0. It is not yet available to a separate Reviewer role.

## 5. Administrative Review Actions

The current workflow provides the following actions.

### Approve

When an administrator approves a submission, the content is published.

### Request Changes

When an administrator requests changes:

- The content returns to Draft status.
- The administrator can provide a review note.
- The contributor receives the change request through the plugin's notification process.
- The contributor can revise and resubmit eligible content.

### Trash

Administrators can move submissions to Trash when they should no longer remain in the workflow.

The current interface does not provide a separate Reject action. Moving an item to Trash is distinct from requesting changes.

## 6. Contributor Editing Restrictions

Contributors can edit their own eligible content while it remains in an editable workflow state, such as Draft or Pending Review, including after changes have been requested.

Approved content is no longer editable by the contributor through the normal contributor workflow.

Items moved to Trash are also unavailable for normal contributor editing.

Administrators retain their administrative control over content.

## 7. Security and Scope Enforcement

Contributor restrictions must not rely only on hiding interface elements.

The plugin implements server-side authorization and scope checks, including restrictions for supported REST API operations.

Current enforcement areas include:

- Contributor permissions
- Configured Course Group and Semester scope
- Supported content post types
- Content ownership
- Save and edit operations
- Supported REST API operations

### Subject Offering compatibility limitation

The current v1.1.0 implementation still contains earlier Semester-based assumptions, including checks involving Semester information on Subjects and resources.

The current platform instead uses Subject Offering records to establish the relationship between a Subject, Course Group, and Semester.

Full compatibility requires updating the plugin to:

- Resolve contributor scope through Subject Offering records.
- Validate assigned Course Groups and Semesters against those offerings.
- Validate the Subject and Subject Offering relationships on Study Materials and Question Papers.
- Apply consistent authorization checks through the WordPress interface, server-side operations, and supported REST API endpoints.

These changes are planned for a future update and are not implemented in v1.1.0.

Administrators should account for this limitation when configuring and testing contributor access.

## 8. Current Role Responsibilities

| Role | Current responsibility |
|---|---|
| Administrator | Manage plugin settings, contributors, assignments, and review submissions |
| Contributor | Create and edit eligible content within the permissions enforced by the current plugin |

There is no separate Reviewer role in v1.1.0.

## 9. Planned Reviewer Workflow

A dedicated Reviewer role is planned for a future plugin update.

The proposed workflow is:

1. Administrator assigns one or more Course Groups to a Reviewer.
2. Contributor submits academic content.
3. Reviewer accesses the Review Queue for assigned Course Groups.
4. Reviewer approves the submission or requests changes with a note.
5. Approved content is published; requested changes return the content to Draft.

The planned Reviewer role will have limited review permissions.

Reviewers will be restricted to their assigned Course Groups and will not have access to plugin settings, contributor management, user administration, or general site administration.

The plugin must enforce these permissions through server-side capability checks, not merely by hiding administrative interface elements.

This workflow is a planned enhancement and must not be treated as an available v1.1.0 feature.

## 10. Related Documentation

- [Academic Content Workflow](academic-content-workflow.md)
- [ACF Field Configuration](../configuration/acf-field-configuration.md)
- [CPT UI Configuration](../configuration/cpt-ui-configuration.md)
- [Platform Architecture](../architecture/platform-architecture.md)
