# VaraStudy Platform – Installation and Setup Guide

## 1. Introduction

This guide explains how to install and configure the VaraStudy Platform on a WordPress website.

VaraStudy consists of three main parts:

1. WordPress academic content configuration.
2. VaraStudy Vault Theme.
3. VaraStudy Vault Access Control Plugin.

The theme and plugin are maintained as independent components. CPT UI and Advanced Custom Fields (ACF) provide the academic content structure used by the platform.

## 2. Requirements

### Software requirements

| Component | Requirement |
|---|---|
| WordPress | 6.0 or later |
| PHP | 7.4 or later |
| Custom Post Type UI | Required, or an equivalent post type and taxonomy registration solution |
| Advanced Custom Fields | Required |
| VaraStudy Vault Theme | Required for the VaraStudy frontend |
| VaraStudy Vault Access Control | Required for contributor access management |

Check the individual component repositories for updated requirements and compatibility information before installation.

### Reference environment

The supplied VaraStudy site configuration was captured with the following environment:

| Component | Version / Environment |
|---|---|
| WordPress | 7.1.5 |
| PHP | 8.4.28 |
| Database server | 11.8.10 (reported version; verify the database product) |
| Advanced Custom Fields PRO | 6.8.7 |
| Custom Post Type UI | 1.19.3 |
| Web server | Apache |

These are reference environment details, not minimum requirements.

## 3. Installation Order

Follow this order:

1. Install WordPress.
2. Install and activate CPT UI.
3. Install and activate ACF.
4. Register the academic post types and taxonomy.
5. Configure the ACF field groups.
6. Install and activate the VaraStudy Vault theme.
7. Configure frontend pages and navigation.
8. Install the Access Control plugin.
9. Review the plugin's compatibility limitations and complete the required security testing before enabling contributor accounts for production use.

**Important:** Access Control v1.1.0 does not yet implement the complete Subject Offering-based scope model. See Sections 10 and 11 before enabling contributors.

## 4. Install WordPress

Install WordPress on the intended hosting environment.

After installation:

1. Log in to the WordPress Administration Dashboard.
2. Configure the website title and general settings.
3. Set the correct timezone.
4. Configure permalink settings.
5. Enable HTTPS where supported.
6. Create a secure administrator account.
7. Configure regular database and file backups.

## 5. Install Required Plugins

### 5.1 Custom Post Type UI

CPT UI registers the academic custom post types and taxonomy.

1. Open **Plugins → Add New**.
2. Search for Custom Post Type UI.
3. Install and activate it.

### 5.2 Advanced Custom Fields

ACF provides the academic custom fields and relationships.

1. Open **Plugins → Add New**.
2. Search for Advanced Custom Fields.
3. Install and activate the required ACF version.

The supplied VaraStudy configuration uses ACF PRO 6.8.7.

CPT UI and ACF are independent WordPress plugins. They are not bundled into the VaraStudy Vault theme.

## 6. Configure Custom Post Types and Taxonomy

Use CPT UI to register the following post types.

### 6.1 Custom Post Types

| Post type slug | Display label | Archive | REST API |
|---|---|---|---|
| `subjects` | Subjects | Enabled | Enabled |
| `subject-offerings` | Subject Offerings | Disabled | Enabled |
| `study-materials` | Study Materials | Enabled | Enabled |
| `question-papers` | Question Papers | Enabled | Enabled |
| `timetable` | Timetables | Enabled (`timetables`) | Enabled |

The supplied configuration uses the following additional settings:

- Public: enabled.
- Publicly queryable: enabled.
- Show UI: enabled.
- Capability type: `post`.
- Hierarchical: disabled.
- Query variable: enabled.

The `subject-offerings` post type supports:

- Title
- Revisions
- Author

The other listed post types support:

- Title
- Editor
- Featured Image

Use the supplied CPT UI configuration as the reference for labels, rewrite settings, menu icons, and other registration options.

### 6.2 Course Group Taxonomy

Register the taxonomy:

`course_group`

Configuration:

- Hierarchical: enabled.
- Public: enabled.
- Publicly queryable: enabled.
- Show UI: enabled.
- Show in REST: enabled.
- Show admin column: enabled.

The supplied taxonomy configuration associates it with:

- Posts
- Pages
- Subjects
- Subject Offerings
- Study Materials
- Question Papers

Create the required Course Group terms, for example:

- B.Com Computer Applications
- B.Com General

Registering a post type does not automatically create its taxonomy terms.

## 7. Configure ACF Field Groups

Create the following field groups and assign each to its specified post type.

### 7.1 Subject Details

Location rule: Post Type is `subjects`.

| Field label | Field name | Type |
|---|---|---|
| Subject Code | `subject_code` | Text |
| Subject Description | `subject_description` | Textarea |

There is no Semester field on the Subject.

### 7.2 Subject Offering Details

Location rule: Post Type is `subject-offerings`.

| Field label | Field name | Type | Configuration |
|---|---|---|---|
| Subject | `subject` | Post Object | Post type: `subjects`; return: Object; single |
| Course Group | `course_group` | Taxonomy | Taxonomy: `course_group`; save terms and load terms enabled; return: ID |
| Semester | `semester` | Select | Values 1–6; return: Value |

Semester choices:

- `1` — Semester 1
- `2` — Semester 2
- `3` — Semester 3
- `4` — Semester 4
- `5` — Semester 5
- `6` — Semester 6

### 7.3 Study Material Details

Location rule: Post Type is `study-materials`.

| Field label | Field name | Type | Configuration |
|---|---|---|---|
| Subject | `subject` | Post Object | Post type: `subjects`; return: Object; single |
| Subject Offering | `subject_offering` | Post Object | Post type: `subject-offerings`; return: ID; multiple |
| Resource Category | `resource_category` | Select | Theory, Lab, Skill |
| Theory Resource Type | `theory_resource_type` | Select | Conditional on Theory |
| Lab Resource Type | `lab_resource_type` | Select | Conditional on Lab |
| Skill Resource Type | `skill_resource_type` | Select | Conditional on Skill |
| Unit, Lesson or Experiment | `unit_lesson` | Text | — |
| PDF File | `pdf_file` | File | Return: Array |
| Resource Link | `resource_link` | URL | — |
| Learning Objectives | `learning_objectives` | Textarea | — |
| Quick Revision | `quick_revision` | Textarea | — |
| Practice Questions | `practice_questions` | Textarea | — |

Resource Category values:

- `theory`
- `lab`
- `skill`

Theory Resource Type values:

- `notes`
- `lesson_notes`
- `pdf`
- `other`

Lab Resource Type values:

- `lab_manual`
- `viva`
- `practical`
- `other`

Skill Resource Type values:

- `notes`
- `lesson_notes`
- `practical`
- `viva`
- `other`

Configure conditional logic so only the relevant resource-type field is displayed for the selected category.

### 7.4 Question Paper Details

Location rule: Post Type is `question-papers`.

| Field label | Field name | Type | Configuration |
|---|---|---|---|
| Subject | `subject` | Post Object | Post type: `subjects`; return: Object; single |
| Subject Offering | `subject_offering` | Post Object | Post type: `subject-offerings`; return: ID; multiple |
| Exam Type | `exam_type` | Select | Return: Value |
| Question Paper PDF | `question_paper_pdf` | File | Return: Array |
| Academic Year | `academic_year` | Text | — |

Exam Type values:

- `mid_semester`
- `semester_end`

### 7.5 Important ACF Relationship Rules

The following rules are part of the VaraStudy data model:

1. Each Subject Offering references one Subject.
2. Each Subject Offering stores its Course Group and Semester.
3. Study Materials retain both `subject` and `subject_offering` relationships.
4. Question Papers retain both `subject` and `subject_offering` relationships.
5. The Subject selected directly on a resource must match the Subject connected through every selected Subject Offering.
6. Semester is maintained on Subject Offering, not duplicated on Subject or resource records.

Both resource relationships serve distinct purposes. Do not remove either relationship.

## 8. Create Academic Records

After configuring CPT UI and ACF, create academic records in this order:

1. Create Course Group terms.
2. Create Subject records.
3. Create Subject Offering records.
4. Link each offering to its Subject.
5. Assign its Course Group.
6. Set its Semester.
7. Create Study Materials and Question Papers.
8. Link each resource to its Subject and corresponding Subject Offering records.

### Example

```text
Course Group:
  B.Com Computer Applications

Subject:
  Business Organization and Management

Subject Offering:
  Subject: Business Organization and Management
  Course Group: B.Com Computer Applications
  Semester: 1

Study Material:
  Subject: Business Organization and Management
  Subject Offering: Corresponding Offering

Question Paper:
  Subject: Business Organization and Management
  Subject Offering: Corresponding Offering
```

The same Subject can be reused in another Course Group or Semester by creating another Subject Offering.

A resource may reference multiple Subject Offerings, provided that the Subject connected to every selected offering matches the resource's directly selected Subject.

## 9. Install VaraStudy Vault Theme

Repository:

https://github.com/Varaprasad-Jada/varastudy-vault

Installation:

1. Download the theme ZIP from the repository.
2. Open **Appearance → Themes**.
3. Select **Add New → Upload Theme**.
4. Upload the ZIP file.
5. Install and activate VaraStudy Vault.
6. Open **Settings → Permalinks** and save the permalink settings once.

After activation:

- Create and assign the required navigation menus.
- Configure the necessary WordPress pages.
- Check the academic frontend.
- Verify Course Group, Semester, and Subject navigation.
- Verify Study Materials and Question Papers pages.
- Test breadcrumbs, filters, and pagination.

The theme does not register the academic post types, taxonomy, or ACF fields. These must be configured separately.

## 10. Install VaraStudy Vault Access Control

Repository:

https://github.com/Varaprasad-Jada/varastudy-vault-access-control

Installation:

1. Download the plugin ZIP from the repository.
2. Open **Plugins → Add New → Upload Plugin**.
3. Upload the ZIP.
4. Install and activate VaraStudy Vault Access Control.

The plugin is independent of the VaraStudy Vault theme.

### 10.1 Settings available in v1.1.0

Open:

**VaraStudy Access → Settings**

The current Settings page provides:

| Setting | Purpose |
|---|---|
| Subject post type | Selects the post type representing subjects. |
| Resource post types | Selects the content types contributors submit. |
| Course group taxonomy | Selects the taxonomy used for contributor assignments. |
| Subject field name | Identifies the resource's linked Subject metadata field. |
| Semester field name | Identifies the Semester metadata field. |
| Number of semesters | Sets the allowed semester count, from 1 to 12. |
| Resources with their own semester | Selects resource types expected to store a Semester value directly. |
| Protect uploaded files | Optional non-image upload protection for supported Apache and LiteSpeed environments. |

A fresh plugin installation displays a setup notice when the required configuration has not been completed.

### 10.2 Current compatibility limitation

The v1.1.0 plugin still contains logic based on the earlier Subject-Semester model.

Its current scope logic expects Semester information on the Subject, or directly on selected resource types.

The current VaraStudy academic model stores Semester on Subject Offering instead.

Therefore, the v1.1.0 Settings fields cannot fully represent the updated Subject Offering-based scope model.

A successful plugin installation or Settings save does not prove that contributor Course Group and Semester restrictions correctly enforce the current academic relationships.

Full Subject Offering-based scope validation is planned for a future plugin update.

Until that compatibility work and its security tests are complete, do not rely on v1.1.0 as the enforcement layer for the updated Subject Offering model in production.

## 11. Contributor and Review Workflow

### 11.1 Current v1.1.0 workflow

The current plugin provides administrator-managed contributor access and a Review Queue.

Implemented workflow capabilities include:

- Administrators manage contributor assignments.
- Contributors submit content through the configured content types.
- Submissions can enter the administrative Review Queue.
- Administrators can approve submissions.
- Administrators can request changes with a review note.
- Request Changes returns the content to Draft.
- Contributors cannot normally edit approved or trashed content.

The current v1.1.0 contributor scope implementation has the Subject Offering compatibility limitation described in Section 10.

### 11.2 Planned workflow improvements

After Subject Offering compatibility is implemented and tested, the intended workflow is:

1. An administrator configures the plugin.
2. An administrator assigns permitted Course Groups and Semesters through the supported academic relationships.
3. Contributors submit content within their assigned scope.
4. Submissions enter the Review Queue.
5. An authorized reviewer reviews each submission.
6. The reviewer approves the submission or requests changes.
7. A submission requiring changes returns to Draft with a review note.
8. Approved content can be published.

A dedicated Reviewer role with assigned Course Group restrictions is planned for a future update. It is not currently available in v1.1.0.

## 12. Timetable

The `timetable` custom post type is registered in the supplied CPT UI configuration.

However, the current timetable display is implemented as static HTML and CSS within a normal WordPress Page.

It is not a dynamic timetable management system.

Changes to the displayed schedule require manual updates to the page content or code.

## 13. Installation Verification

### Academic configuration

- [ ] Required post types are registered.
- [ ] Course Group taxonomy is registered.
- [ ] Required Course Group terms are created.
- [ ] Subject Details fields are configured.
- [ ] Subject Offering Details fields are configured.
- [ ] Study Material Details fields are configured.
- [ ] Question Paper Details fields are configured.

### Academic relationships

- [ ] Subject Offerings reference the correct Subjects.
- [ ] Course Groups are assigned correctly.
- [ ] Semester values are configured on Subject Offerings.
- [ ] Study Materials reference both Subject and Subject Offering.
- [ ] Question Papers reference both Subject and Subject Offering.
- [ ] Resource Subject and every selected Offering's Subject are consistent.

### Theme

- [ ] Theme activates successfully.
- [ ] Navigation menus are assigned.
- [ ] Academic frontend loads.
- [ ] Course Group and Semester navigation works.
- [ ] Subject pages display correctly.
- [ ] Study Materials display correctly.
- [ ] Question Papers display correctly.
- [ ] Breadcrumbs and archive filters are tested.
- [ ] Timetable page displays correctly.

### Access Control

- [ ] Plugin activates successfully.
- [ ] Current v1.1.0 compatibility limitations are understood.
- [ ] Subject Offering-based scope compatibility is implemented before relying on the plugin for production contributor restrictions.
- [ ] Contributor permissions are tested through the administration interface.
- [ ] Direct URL and REST API access restrictions are tested.
- [ ] Review Queue workflow is tested.
- [ ] Approval and Request Changes actions are tested.
- [ ] Contributor access is re-tested after configuration changes.

## 14. Maintenance and Security

For a production installation:

- Keep WordPress, themes, and plugins updated.
- Maintain regular database and file backups.
- Use HTTPS.
- Restrict administrator access.
- Test updates in a staging environment where possible.
- Verify contributor permissions after configuration changes.
- Monitor compatibility between WordPress, CPT UI, ACF, the theme, and the plugin.

Self-hosting does not eliminate hosting, configuration, backup, security, or maintenance responsibilities.

## 15. Related Documentation

- [Platform README](../../README.md)
- [Platform Architecture](../architecture/platform-architecture.md)
- [Academic Data Model](../architecture/academic-data-model.md)

## 16. Component Repositories

- [VaraStudy Vault Theme](https://github.com/Varaprasad-Jada/varastudy-vault)
- [VaraStudy Vault Access Control](https://github.com/Varaprasad-Jada/varastudy-vault-access-control)
- [VaraStudy Platform Documentation](https://github.com/Varaprasad-Jada/varastudy-platform)

---

**Project:** VaraStudy Platform  
**Document:** Installation and Setup Guide  
**Category:** Installation
