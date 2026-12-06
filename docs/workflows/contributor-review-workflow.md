# Contributor Review Workflow

This document describes the contributor submission and administrative review process in VaraStudy Vault Access Control.

## 1. Overview

VaraStudy Vault Access Control restricts contributors to their assigned academic scope and provides an administrative review process before content is published.

The current v1.1.0 workflow uses administrators for content review. A separate Reviewer role is planned for a future update and is not part of the current implementation.

## 2. Contributor Access

Administrators configure contributor access through the Access Control plugin.

A contributor's access can be restricted by:
- Assigned Course Group(s)
- Assigned Semester(s)
- Contributor account activation status

Contributors can create content only within their permitted academic scope.

The plugin applies access restrictions through server-side checks, including supported REST API operations.

## 3. Content Submission

Contributors can submit supported academic content, such as Study Materials and Question Papers, within their assigned scope.

The submission process is:

1. Contributor creates academic content.
2. Contributor fills in the required fields and academic relationships.
3. Content is saved for review.
4. The administrator reviews the submission through the Review Queue.

Submission does not automatically grant publication permission.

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

## 5. Administrative Review Actions

The current workflow provides the following actions.

### Approve

When an administrator approves a submission, the content is published.

### Request Changes

When an administrator requests changes:

- The content returns to Draft status.
- The administrator can provide a review note.
- The contributor receives the change request through the configured notification process.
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

The plugin applies server-side authorization and scope validation to protect content operations.

Relevant enforcement areas include:
- Contributor permissions
- Assigned Course Group and Semester scope
- Supported post types
- Content ownership
- Save and edit operations
- REST API access

Administrators should test both the normal WordPress interface and supported API operations when validating access restrictions.

## 8. Current Role Responsibilities

| Role | Current responsibility |
|---|---|
| Administrator | Manage settings, contributors, assignments, and review submissions |
| Contributor | Create and edit eligible content within assigned scope |

There is no separate Reviewer role in v1.1.0.

## 9. Planned Reviewer Workflow

A dedicated Reviewer role is planned for a future plugin update.

The proposed workflow is:

1. Administrator assigns one or more Course Groups to a Reviewer.
2. Contributor submits academic content.
3. Reviewer accesses the Review Queue for assigned Course Groups.
4. Reviewer approves the submission or requests changes with a note.
5. Approved content is published; requested changes return the content to Draft.

The planned Reviewer role will have limited review permissions. It will not have access to plugin settings, contributor management, user administration, or general site administration.

This workflow is a planned enhancement and must not be treated as an available v1.1.0 feature.

## 10. Related Documentation

- [Academic Content Workflow](academic-content-workflow.md)
- [ACF Field Configuration](../configuration/acf-field-configuration.md)
- [CPT UI Configuration](../configuration/cpt-ui-configuration.md)
- [Platform Architecture](../architecture/platform-architecture.md)
