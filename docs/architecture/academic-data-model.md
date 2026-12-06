
# VaraStudy Academic Data Model

## 1. Purpose

This document describes the academic data model used by the VaraStudy Platform.

VaraStudy uses WordPress custom post types, a custom taxonomy and Advanced Custom Fields (ACF) to organise academic information and connect learning resources to their corresponding academic context.

The model separates reusable Subject records from Subject Offerings so that the same subject can be used across different course groups and semesters without unnecessary duplication.

## 2. Academic Content Structure

The platform uses the following custom post types and taxonomy.

| Name | WordPress type | Slug | Purpose |
|---|---|---|---|
| Subjects | Custom Post Type | `subjects` | Stores reusable subject information. |
| Subject Offerings | Custom Post Type | `subject-offerings` | Connects subjects to course groups and semesters. |
| Study Materials | Custom Post Type | `study-materials` | Stores academic learning resources. |
| Question Papers | Custom Post Type | `question-papers` | Stores examination papers. |
| Timetable | Custom Post Type | `timetable` | Registered content type for timetable-related content. |
| Course Group | Custom Taxonomy | `course_group` | Organises academic content by course group. |

Custom Post Type UI (CPT UI) is used to configure these post types and the taxonomy.

## 3. Course Group Taxonomy

**Taxonomy slug:** `course_group`

Course Group represents an academic programme or group, such as:

- B.Com Computer Applications
- B.Com General

It provides the course-level classification used by the academic structure.

The taxonomy is also used by the Subject Offering model to identify the course context in which a subject is offered.

## 4. Subjects

**Post type:** `subjects`

A Subject represents a reusable academic subject record.

### ACF Field Group: Subject Details

| Field name | Field type | Purpose |
|---|---|---|
| `subject_code` | Text | Stores the subject code. |
| `subject_description` | Textarea | Stores the subject description. |

A Subject does not maintain an independent Semester field.

The same Subject can be associated with multiple academic contexts through separate Subject Offering records.

## 5. Subject Offerings

**Post type:** `subject-offerings`

A Subject Offering represents a specific academic offering of a Subject.

### ACF Field Group: Subject Offering Details

| Field name | Field type | Configuration |
|---|---|---|
| `subject` | Post Object | References one post from the `subjects` post type. |
| `course_group` | Taxonomy | References the `course_group` taxonomy; saves and loads terms; returns term ID. |
| `semester` | Select | Provides semester values from 1 to 6. |

Each Subject Offering connects:

- One Subject
- One Course Group
- One Semester

### Example

```text
Subject: Business Organization and Management

Subject Offering A
  Subject: Business Organization and Management
  Course Group: B.Com General
  Semester: 1

Subject Offering B
  Subject: Business Organization and Management
  Course Group: B.Com Computer Applications
  Semester: 1
```

Both offerings reference the same Subject record.

This approach avoids creating duplicate Subject records when a subject is used in multiple course groups or semesters.

## 6. Study Materials

**Post type:** `study-materials`

Study Materials stores learning resources associated with academic subjects and their offerings.

### ACF Field Group: Study Material Details

| Field name | Field type | Purpose |
|---|---|---|
| `subject` | Post Object | References the associated Subject. |
| `subject_offering` | Post Object | References one or more applicable Subject Offering records. |
| `resource_category` | Select | Classifies the resource as theory, lab or skill. |
| `theory_resource_type` | Select | Identifies the theory resource type. |
| `lab_resource_type` | Select | Identifies the laboratory resource type. |
| `skill_resource_type` | Select | Identifies the skill resource type. |
| `unit_lesson` | Text | Identifies the unit, lesson or experiment. |
| `pdf_file` | File | Stores or references the resource PDF. |
| `resource_link` | URL | Provides an external resource link. |
| `learning_objectives` | Textarea | Describes the learning objectives. |
| `quick_revision` | Textarea | Stores quick revision content. |
| `practice_questions` | Textarea | Stores practice questions. |

The `subject_offering` Post Object field is configured to allow multiple selections and returns post IDs.

### Resource Categories

**Theory**

- `notes`
- `lesson_notes`
- `pdf`
- `other`

**Lab**

- `lab_manual`
- `viva`
- `practical`
- `other`

**Skill**

- `notes`
- `lesson_notes`
- `practical`
- `viva`
- `other`

The resource-type fields are conditionally displayed according to the selected resource category.

## 7. Question Papers

**Post type:** `question-papers`

Question Papers stores examination papers associated with academic subjects and their offerings.

### ACF Field Group: Question Paper Details

| Field name | Field type | Purpose |
|---|---|---|
| `subject` | Post Object | References the associated Subject. |
| `subject_offering` | Post Object | References one or more applicable Subject Offering records. |
| `exam_type` | Select | Identifies the examination type. |
| `question_paper_pdf` | File | Stores or references the question paper PDF. |
| `academic_year` | Text | Stores the academic year. |

The `subject_offering` Post Object field is configured to allow multiple selections and returns post IDs.

### Examination Types

- `mid_semester`
- `semester_end`

Question Papers does not maintain an independent Semester field. Its academic semester context is obtained through the associated Subject Offering records.

## 8. Subject and Subject Offering Relationships

Study Materials and Question Papers intentionally maintain both:

- `subject`
- `subject_offering`

These relationships have different responsibilities.

**Subject relationship**

Identifies the academic subject to which the resource belongs.

**Subject Offering relationship**

Identifies the specific academic contexts in which the resource is used, including their Course Groups and Semesters.

Both relationships must remain consistent.

The Subject selected directly on a resource must match the Subject referenced by every selected Subject Offering.

For example, if a resource selects two Subject Offerings, both offerings must reference the same Subject selected in the resource's direct `subject` field.

The multiple-selection configuration allows one resource to be associated with more than one applicable academic offering without removing the direct Subject relationship.

This consistency is important for correct academic organisation, frontend navigation and future contributor access validation.

## 9. Semester as the Source of Truth

Semester is maintained on the Subject Offering through the `semester` ACF field.

The platform does not use separate Semester fields on:

- Subject
- Study Material
- Question Paper

The Subject Offering is the authoritative source for determining the Course Group and Semester associated with a resource.

When a resource references multiple Subject Offerings, each selected offering provides its own Course Group and Semester context.

This avoids duplicating academic values directly on resource records.

## 10. Academic Data Relationships

The conceptual relationships are represented below.

```text
Course Group (Taxonomy)
          |
          |
          v
   Subject Offering
          |
          +------ Subject
          |
          +------ Semester
          |
          +------ Study Materials
          |          |
          |          +------ subject
          |          +------ subject_offering (multiple)
          |
          +------ Question Papers
                     |
                     +------ subject
                     +------ subject_offering (multiple)
```

A Subject can be referenced by multiple Subject Offerings.

Each Study Material and Question Paper retains both a direct Subject relationship and one or more Subject Offering relationships.

The direct Subject relationship and every selected Subject Offering must refer to the same Subject.

## 11. Frontend Usage

Subject Offering is primarily an academic relationship and context record.

Students browse Subjects and their associated resources rather than treating every Subject Offering as a separate subject.

The VaraStudy Vault theme uses the selected offering context to present the relevant academic navigation and associated resources.

The academic structure supports navigation through:

**Course Group → Semester → Subject → Learning Resources**

## 12. Contributor Access Control Relationship

The VaraStudy Vault Access Control plugin manages contributor access to academic content.

The academic structure provides the information needed to determine whether a contributor is permitted to work within an assigned Course Group and Semester.

The plugin also provides an administrative Review Queue for reviewing submitted content.

The current plugin version, v1.1.0, still contains assumptions from the earlier Subject and Semester-based structure. Complete contributor scope validation through the current Subject Offering relationships has not yet been implemented.

The planned compatibility update must account for multiple Subject Offering selections and verify that the direct Subject relationship matches every selected offering.

The current plugin version must not be assumed to enforce the complete updated academic model.

## 13. Timetable

The `timetable` custom post type is registered in CPT UI configuration.

However, the current timetable display is implemented as a normal WordPress Page using static HTML and CSS.

The current implementation is not a dynamic timetable management system.

## 14. Technical Dependencies

The academic data structure depends on:

- WordPress
- Custom Post Type UI (CPT UI)
- Advanced Custom Fields (ACF)

The VaraStudy Vault theme provides the academic frontend.

The VaraStudy Vault Access Control plugin provides contributor access restrictions and editorial review functionality.

CPT UI and ACF are separate WordPress plugins and are not bundled into the theme.

## 15. Data Model Principles

The VaraStudy academic data model follows these principles:

1. Reuse Subject records rather than creating unnecessary duplicates.
2. Represent academic context through Subject Offerings.
3. Use Course Group and Semester information from Subject Offering.
4. Retain both Subject and Subject Offering relationships on Study Materials and Question Papers.
5. Allow resources to reference multiple applicable Subject Offerings.
6. Ensure the direct Subject and every selected Subject Offering on a resource are consistent.
7. Keep academic data organisation separate from frontend presentation.
8. Align contributor access validation with the academic relationships when the plugin compatibility update is implemented.

---

**Project:** VaraStudy Platform  
**Document:** Academic Data Model  
**Category:** Architecture  
**Status:** Current data model documentation
