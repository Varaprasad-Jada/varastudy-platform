# ACF Field Configuration

This document describes the Advanced Custom Fields (ACF) field groups used by VaraStudy Vault.

ACF defines the additional academic information and relationships attached to the platform's custom post types. The theme and Access Control plugin use these fields when retrieving, organising, validating and displaying academic content.

**Important:** The VaraStudy Vault theme does not automatically create these ACF field groups. They must be configured separately using ACF or imported from a compatible ACF JSON export.

## 1. Field group overview

| Field Group | Assigned Post Type | Purpose |
|---|---|---|
| Subject Details | `subjects` | Stores subject information |
| Subject Offering Details | `subject-offerings` | Connects subjects with course groups and semesters |
| Study Material Details | `study-materials` | Stores resource information and academic relationships |
| Question Paper Details | `question-papers` | Stores examination paper information and academic relationships |

## 2. Subject Details

**Location rule:** Post Type is equal to `subjects`.

| Field Label | Field Name | Field Type | Purpose |
|---|---|---|---|
| Subject Code | `subject_code` | Text | Identifies the subject using its academic code |
| Subject Description | `subject_description` | Textarea | Provides a description of the subject |

The Subject record stores reusable subject information.

It does not store Semester. Semester information belongs to the Subject Offering.

## 3. Subject Offering Details

**Location rule:** Post Type is equal to `subject-offerings`.

| Field Label | Field Name | Field Type | Configuration |
|---|---|---|---|
| Subject | `subject` | Post Object | Selects a record from `subjects`; returns an object |
| Course Group | `course_group` | Taxonomy | Uses `course_group`; Select field; saves and loads terms; returns term ID |
| Semester | `semester` | Select | Values 1–6 |

### Semester choices

| Stored Value | Display Label |
|---|---|
| `1` | Semester 1 |
| `2` | Semester 2 |
| `3` | Semester 3 |
| `4` | Semester 4 |
| `5` | Semester 5 |
| `6` | Semester 6 |

### Purpose

A Subject Offering represents the academic context in which a subject is available.

For example, the same Subject can be connected to different Course Groups or Semesters through separate Subject Offering records.

**Source of truth:** The Subject Offering's `semester` field is the authoritative semester value used by the academic data model.

## 4. Study Material Details

**Location rule:** Post Type is equal to `study-materials`.

| Field Label | Field Name | Field Type | Purpose |
|---|---|---|---|
| Subject | `subject` | Post Object | Links the resource to a Subject |
| Subject Offering | `subject_offering` | Post Object | Links the resource to one or more Subject Offerings |
| Resource Category | `resource_category` | Select | Identifies the resource category |
| Theory Resource Type | `theory_resource_type` | Select | Identifies the type of theory resource |
| Lab Resource Type | `lab_resource_type` | Select | Identifies the type of laboratory resource |
| Skill Resource Type | `skill_resource_type` | Select | Identifies the type of skill-paper resource |
| Unit, Lesson or Experiment | `unit_lesson` | Text | Identifies the relevant unit, lesson or experiment |
| PDF File | `pdf_file` | File | Stores the resource PDF |
| Resource Link | `resource_link` | URL | Links to an external resource |
| Learning Objectives | `learning_objectives` | Textarea | Describes learning objectives |
| Quick Revision | `quick_revision` | Textarea | Stores revision points |
| Practice Questions | `practice_questions` | Textarea | Stores practice questions |

### 4.1 Subject relationship

- Post type: `subjects`
- Return format: Object
- Multiple selection: Disabled

Each study material has a direct Subject relationship.

### 4.2 Subject Offering relationship

- Post type: `subject-offerings`
- Return format: ID
- Multiple selection: Enabled

The field supports selecting multiple Subject Offering records.

This allows a resource to be associated with more than one academic offering where appropriate.

The Subject and Subject Offering relationships are retained together because they serve different purposes.

### 4.3 Resource Category choices

| Stored Value | Display Label |
|---|---|
| `theory` | Theory |
| `lab` | Lab |
| `skill` | Skill Paper |

### 4.4 Conditional resource types

The resource-type fields appear according to the selected Resource Category.

**Theory Resource Type**

| Stored Value | Display Label |
|---|---|
| `notes` | Notes |
| `lesson_notes` | Lesson Notes |
| `pdf` | PDF Material |
| `other` | Other |

Displayed when `resource_category` equals `theory`.

**Lab Resource Type**

| Stored Value | Display Label |
|---|---|
| `lab_manual` | Lab Manual |
| `viva` | Viva Questions |
| `practical` | Practical Exercise |
| `other` | Other |

Displayed when `resource_category` equals `lab`.

**Skill Resource Type**

| Stored Value | Display Label |
|---|---|
| `notes` | Notes |
| `lesson_notes` | Lesson Notes |
| `practical` | Practical Exercise |
| `viva` | Viva Questions |
| `other` | Other |

Displayed when `resource_category` equals `skill`.

## 5. Question Paper Details

**Location rule:** Post Type is equal to `question-papers`.

| Field Label | Field Name | Field Type | Purpose |
|---|---|---|---|
| Subject | `subject` | Post Object | Links the question paper to a Subject |
| Subject Offering | `subject_offering` | Post Object | Links the question paper to one or more Subject Offerings |
| Exam Type | `exam_type` | Select | Identifies the examination type |
| Question Paper PDF | `question_paper_pdf` | File | Stores the question paper PDF |
| Academic Year | `academic_year` | Text | Records the academic year |

### 5.1 Subject relationship

- Post type: `subjects`
- Return format: Object
- Multiple selection: Disabled

### 5.2 Subject Offering relationship

- Post type: `subject-offerings`
- Return format: ID
- Multiple selection: Enabled

The field supports multiple Subject Offering selections, matching the relationship configuration used by Study Materials.

### 5.3 Exam Type choices

| Stored Value | Display Label |
|---|---|
| `mid_semester` | Mid-Semester |
| `semester_end` | Semester-End Exam |

## 6. Academic relationship model

The academic relationships are structured around Subject Offerings.

- A Subject Offering references one Subject.
- A Subject Offering is associated with one Course Group.
- A Subject Offering stores the Semester for that Subject within that Course Group.
- Study Materials and Question Papers each retain a direct Subject relationship.
- Both resource types also support one or more Subject Offering relationships.

The relationship structure is:

**Course Group → Subject Offering → Subject**

**Study Materials / Question Papers → Subject + Subject Offering(s)**

The relationships have distinct responsibilities:

- Course Group classifies the academic programme.
- Subject Offering connects a Subject to a Course Group and Semester.
- Subject identifies the reusable academic subject.
- Study Materials and Question Papers store learning and examination resources.

Both resource types retain the direct `subject` field and the `subject_offering` field.

The linked Subject and every selected Subject Offering must be consistent. A resource must not be associated with an offering belonging to a different Subject.

The application and Access Control plugin should validate this relationship rather than relying only on editor selections.
## 7. Important configuration rules

1. Do not add a duplicate Semester field to Subject Details.
2. Do not add a duplicate Semester field to Question Paper Details.
3. Maintain Semester on Subject Offering as the source of truth.
4. Keep both Subject and Subject Offering relationships on resource records.
5. Preserve the configured field names because theme templates and plugin settings depend on them.
6. Keep the conditional resource-type fields associated with their corresponding Resource Category values.
7. Validate Subject and Subject Offering consistency when resources are saved or submitted.

## 8. Maintenance and migration

Before changing ACF fields or relationships:

1. Back up the WordPress database.
2. Export the current ACF field groups.
3. Review theme code that reads the affected field names.
4. Review Access Control plugin configuration and validation logic.
5. Check existing content that uses the affected fields.
6. Test the changes using sample Subjects, Subject Offerings and resources.

Removing an ACF field definition does not automatically remove previously stored post metadata from the WordPress database. Any metadata cleanup should be treated as a separate migration task.

---

**Configuration principle:** ACF defines the academic data structure. Subject Offerings provide the course and semester context, while resource records retain their direct Subject relationship and their Subject Offering relationship.
