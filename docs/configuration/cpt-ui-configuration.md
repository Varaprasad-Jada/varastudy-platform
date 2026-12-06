# CPT UI Configuration

This document describes the Custom Post Type UI (CPT UI) configuration used by VaraStudy Vault.

CPT UI registers the custom post types and taxonomy used by the platform. The VaraStudy Vault theme uses these registered structures to retrieve and display academic content.

**Important:** The theme does not automatically register these post types or taxonomy. CPT UI must be installed and configured separately.

## 1. Required components

- WordPress
- Custom Post Type UI (CPT UI)
- Advanced Custom Fields (ACF)
- VaraStudy Vault theme
- VaraStudy Vault Access Control plugin

## 2. Custom post types

The following custom post types are registered in the current VaraStudy Vault configuration.

| Post Type Slug | Admin Label | Purpose |
|---|---|---|
| `subjects` | subjects | Stores subject records |
| `subject-offerings` | Subject Offerings | Connects a subject to a course group and semester |
| `study-materials` | Study Materials | Stores notes, learning resources and other study materials |
| `question-papers` | Question Papers | Stores examination question papers |
| `timetable` | Timetables | Registered content type for timetable-related content |

### 2.1 Subjects

- **Post type slug:** `subjects`
- **Public:** Enabled
- **Publicly queryable:** Enabled
- **Show UI:** Enabled
- **Show in REST API:** Enabled
- **Has archive:** Enabled
- **Rewrite:** Enabled
- **Rewrite with front:** Disabled
- **Supports:** Title, Editor, Featured Image
- **Associated taxonomy:** `course_group`
- **Menu icon:** `dashicons-welcome-learn-more`

Subjects represent reusable academic subject records. A subject can be connected to different course groups and semesters through Subject Offering records.

### 2.2 Subject Offerings

- **Post type slug:** `subject-offerings`
- **Public:** Enabled
- **Publicly queryable:** Enabled
- **Show UI:** Enabled
- **Show in REST API:** Enabled
- **Has archive:** Disabled
- **Rewrite:** Enabled
- **Supports:** Title, Revisions, Author
- **Menu icon:** `dashicons-networking`

A Subject Offering connects:

- One Subject
- One Course Group
- One Semester

It provides the academic context in which a subject is offered.

Semester information is maintained through the Subject Offering rather than duplicated in the Subject record.

Subject Offerings are backend relationship records. They are not intended to appear as separate academic resources in the student-facing interface.

### 2.3 Study Materials

- **Post type slug:** `study-materials`
- **Admin label:** Study Materials
- **Public:** Enabled
- **Publicly queryable:** Enabled
- **Show UI:** Enabled
- **Show in REST API:** Enabled
- **Has archive:** Enabled
- **Rewrite:** Enabled
- **Rewrite with front:** Disabled
- **Supports:** Title, Editor, Featured Image
- **Menu icon:** `dashicons-book-alt`

This post type stores supplementary academic resources, including theory notes, lesson notes, laboratory materials and skill-paper resources.

ACF provides the subject and Subject Offering relationships and the resource-specific fields.

### 2.4 Question Papers

- **Post type slug:** `question-papers`
- **Admin label:** Question Papers
- **Public:** Enabled
- **Publicly queryable:** Enabled
- **Show UI:** Enabled
- **Show in REST API:** Enabled
- **Has archive:** Enabled
- **Rewrite:** Enabled
- **Rewrite with front:** Disabled
- **Supports:** Title, Editor, Featured Image
- **Menu icon:** `dashicons-media-document`

This post type stores examination question papers and their associated academic information.

### 2.5 Timetables

- **Post type slug:** `timetable`
- **Admin label:** Timetables
- **Public:** Enabled
- **Publicly queryable:** Enabled
- **Show UI:** Enabled
- **Show in REST API:** Enabled
- **Has archive:** Enabled
- **Archive slug:** `timetables`
- **Associated taxonomy:** `course_group`
- **Supports:** Title, Editor, Featured Image
- **Menu icon:** `dashicons-calendar-alt`

The timetable post type is registered in CPT UI. However, the current timetable display is implemented separately as a normal WordPress page using static HTML and CSS. A dynamic timetable module is not yet implemented.

## 3. Course Group taxonomy

The platform uses one custom taxonomy:

| Setting | Configuration |
|---|---|
| Taxonomy slug | `course_group` |
| Label | Course Groups |
| Singular label | Course Group |
| Public | Enabled |
| Publicly queryable | Enabled |
| Hierarchical | Enabled |
| Show UI | Enabled |
| Show in REST API | Enabled |
| Show admin column | Enabled |
| Rewrite | Enabled |
| Rewrite with front | Enabled |
| Tag cloud | Disabled |

### Associated post types

The `course_group` taxonomy is associated with:

- `post`
- `page`
- `subjects`
- `study-materials`
- `question-papers`
- `subject-offerings`
- `timetable`

Course Groups represent academic programmes or course categories. They provide a way to organise and classify academic content.

## 4. Academic content relationships

The academic structure is based on Subject Offerings.

- Each Subject Offering references one Subject.
- Each Subject Offering is associated with one Course Group.
- Each Subject Offering stores the Semester for that Subject within that Course Group.
- Study Materials and Question Papers each retain a direct Subject relationship.
- Both resource types also support one or more Subject Offering relationships.

The relationship structure is:

**Course Group → Subject Offering → Subject**

**Study Materials / Question Papers → Subject + Subject Offering(s)**

These relationships serve different purposes:

- Course Group classifies the academic programme.
- Subject Offering connects a Subject to a Course Group and Semester.
- Subject identifies the reusable academic subject.
- Study Materials and Question Papers store learning and examination resources.

The Subject selected directly on a resource must match the Subject referenced by every selected Subject Offering.

This consistency should be validated by the application and access-control logic rather than relying only on editor selections.

## 5. Configuration verification

After configuring CPT UI, verify the following:

- All five custom post types are registered.
- The `course_group` taxonomy is registered.
- The taxonomy is associated with the required post types.
- The expected post types are available in the WordPress admin menu.
- REST API visibility is enabled where specified.
- Subject Offering records can be created and linked to Subjects.
- Subject Offering records can be assigned a Course Group.
- Permalinks work after saving the WordPress permalink settings.

If post types or taxonomy settings are changed, review the theme and plugin configuration before using the modified structure.

## 6. Configuration source and maintenance

The configuration documented here is based on the CPT UI Debug Info captured from the VaraStudy Vault installation.

It represents the registered configuration at the time of that capture. It is not a standalone CPT UI import/export package.

When changing the academic content structure:

1. Back up the WordPress database.
2. Review the existing CPT UI configuration.
3. Check ACF relationships and field names.
4. Review the theme's content queries and templates.
5. Review the Access Control plugin's configured post types and taxonomy.
6. Test frontend pages, admin editing and contributor permissions.

Changes to post type slugs or taxonomy names can affect existing content, URLs, theme queries and plugin behaviour. Avoid renaming them without a migration plan.

---

**Configuration principle:** CPT UI defines the content structures, ACF defines the academic fields and relationships, the theme presents the content, and the Access Control plugin enforces contributor permissions and moderation.
