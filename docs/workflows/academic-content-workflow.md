# Academic Content Workflow

This document describes how academic content is structured and connected in VaraStudy Vault.

## 1. Overview

VaraStudy Vault uses a connected academic data model. Course Groups, Subjects, Subject Offerings, Study Materials, and Question Papers each serve a distinct purpose.

The intended relationship is:

**Course Group → Subject Offering → Subject → Academic Resources**

A Subject Offering connects an existing Subject to a specific Course Group and Semester.

## 2. Create Course Groups

Course Groups represent academic programmes or course categories.

Examples:
- B.Com Computer Applications
- B.Com General

Course Groups are managed through the `course_group` taxonomy.

Create the required Course Group terms before configuring Subject Offerings.

## 3. Create Subjects

Create each academic subject once using the `subjects` post type.

Configure the available Subject Details fields:
- Subject Code
- Subject Description

Do not create duplicate Subject records just because the same subject is taught in multiple Course Groups or Semesters.

A Subject represents the academic subject itself, not a particular course or semester placement.

## 4. Create Subject Offerings

Create Subject Offering records using the `subject-offerings` post type.

Each Subject Offering connects:

- **Subject:** The existing Subject record.
- **Course Group:** The relevant Course Group taxonomy term.
- **Semester:** The applicable semester, from 1 to 6.

For example:

| Subject | Course Group | Semester |
|---|---|---|
| Fundamentals of IT | B.Com Computer Applications | 1 |
| Financial Accounting | B.Com General | 1 |
| Fundamentals of IT | Another eligible course group | 2 |

The examples are illustrative. Actual offerings should reflect the institution's curriculum.

### Important

Subject Offerings are relationship records used to establish academic context.

They are not intended to appear as separate academic subjects in the student-facing interface.

The Semester value on each Subject Offering is the source of truth for that offering.

## 5. Add Study Materials

Create resources using the `study-materials` post type.

Configure the resource details:

- **Subject:** Select the relevant Subject.
- **Subject Offering:** Select one or more applicable Subject Offering records.
- **Resource Category:** Choose Theory, Lab, or Skill.
- **Resource Type:** Select the relevant type for the chosen category.
- **Unit / Lesson:** Enter the relevant unit, lesson, or experiment.
- **PDF File:** Attach the resource file when applicable.
- **Resource Link:** Add an external resource URL when applicable.
- **Learning Objectives:** Describe what students should learn.
- **Quick Revision:** Add concise revision content.
- **Practice Questions:** Add relevant practice questions.

The available resource-type fields depend on the selected Resource Category.

### Relationship rules

- The directly selected Subject identifies the academic subject.
- Every selected Subject Offering must reference the same Subject selected on the resource.
- Each selected Subject Offering provides its own Course Group and Semester context.
- Select multiple offerings only when the resource is genuinely applicable to every selected academic context.

The `subject_offering` field supports multiple selections in the ACF configuration.

## 6. Add Question Papers

Create question papers using the `question-papers` post type.

Configure:

- **Subject:** Select the relevant Subject.
- **Subject Offering:** Select one or more applicable Subject Offering records.
- **Exam Type:** Choose Mid-Semester or Semester-End.
- **Question Paper PDF:** Upload the question paper.
- **Academic Year:** Enter the applicable academic year.

The `subject_offering` field supports multiple selections in the ACF configuration.

Every selected Subject Offering must reference the same Subject selected directly on the Question Paper.

Course Group and Semester context are obtained from the linked Subject Offering records rather than from a separate Semester field on the Question Paper.

## 7. Student-Facing Content

The academic relationship model supports presenting resources in their relevant academic context.

Students should navigate through the appropriate Course Group and Semester to find Subjects and their associated resources.

Subject Offering records provide the relationship information behind this navigation. They are not intended to become duplicate student-facing subject entries.

## 8. Data Management Guidelines

Follow these guidelines when managing academic content:

1. Create a Subject only once when it represents the same academic subject.
2. Create a separate Subject Offering for each distinct Course Group and Semester combination.
3. Link each resource to its Subject and one or more applicable Subject Offerings.
4. Ensure every selected Subject Offering references the same Subject selected directly on the resource.
5. Use Subject Offering records as the source of Course Group and Semester information.
6. Avoid creating duplicate Subjects to represent different academic placements.
7. Select multiple offerings only when the resource genuinely applies to all selected academic contexts.
8. Review academic relationships before publishing resources.

## 9. Important Implementation Notes

- Course Groups are managed through the `course_group` taxonomy.
- Subjects are managed through the `subjects` post type.
- Subject Offerings are managed through the `subject-offerings` post type.
- Study Materials are managed through the `study-materials` post type.
- Question Papers are managed through the `question-papers` post type.
- ACF provides the custom fields and relationships used by these records.
- CPT UI provides the custom post types and taxonomy registration.
- The VaraStudy Vault theme handles the student-facing presentation.
- The Access Control plugin provides contributor restrictions and content review workflows.

### Access Control compatibility

VaraStudy Vault Access Control version 1.1.0 does not yet fully enforce contributor scope using the current Subject Offering academic model.

Its existing scope logic still contains assumptions from the earlier Semester-based structure. Therefore, the existence of Subject Offering relationships in ACF does not mean contributor permissions are fully validated against those relationships.

Subject Offering compatibility is planned for a future plugin update. Until that work is implemented and tested, do not assume the plugin fully enforces the current academic model for contributor access.

For exact field names, field types, and relationship settings, refer to [ACF Field Configuration](../configuration/acf-field-configuration.md) and [CPT UI Configuration](../configuration/cpt-ui-configuration.md).
