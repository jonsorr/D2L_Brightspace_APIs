# 🏫 Department Tools

Reports and batch tools for **deans, department chairs, program coordinators, and LMS staff**. They answer questions like "Which courses are empty?", "Which instructors haven't logged in?", and "Which students are at risk?", and they handle jobs like copying, enrolling, and posting news across many courses at once.

Every tool is a **single, self-contained HTML file**. It runs inside your Brightspace site with your existing login, so there are no API keys, servers, or installs.

> 📸 Screenshots show the tools' built-in demo data, not real students or courses.

---

## 📑 Tools in This Folder

| Tool | File |
|------|------|
| ⭐ [Department Tools Dashboard](#-department-tools-dashboard) | `department-dashboard.html` |
| [Department Grades](#department-grades) | `d2l_dean_grade_widget.html` |
| [Course Readiness Audit](#course-readiness-audit) | `course-content-check.html` |
| [Course Template Audit](#course-template-audit) | `course-template-audit.html` |
| [Attendance Check](#attendance-check) | `course-attendance-check.html` |
| [Last Date Instructor Accessed](#last-date-instructor-accessed) | `course-instructor-access.html` |
| [Instructor Tool Usage](#instructor-tool-usage) | `course-tool-usage.html` |
| 🆕 [Students At-Risk Radar](#students-at-risk-radar) | `course-at-risk-radar.html` |
| [Copy Course Batch](#copy-course-batch) | `course-copy-batch.html` |
| [Enrollment Batch CSV Builder](#enrollment-batch-csv-builder) | `course-enrollment-batch.html` |
| [Post News Batch](#post-news-batch) | `course-news-batch.html` |

---

## 🚀 Before You Start

1. **Upload the files** to a folder in **Admin Tools → Public Files**, for example `Department_Tools`.
2. **Open a tool** from its URL while signed in to Brightspace:
   `https://YOUR-BRIGHTSPACE-URL/shared/Department_Tools/department-dashboard.html`
3. **Share it with the right people.** Add the links to a custom navbar link or homepage widget, and use release conditions to control which roles see them. See the [main README](../README.md#2-upload-it-to-d2l-brightspace).

**How these tools find courses:** every tool reads **the signed-in person's own enrollments**, then builds a term picker from the semesters those courses belong to. A dean or chair sees the sections they're attached to in Brightspace. Nothing is scanned until you pick terms and click **Run** (or **Display courses**).

**Shared features**
- 🔑 **Your login, your permissions.** No API keys and no special org-structure permissions needed.
- 🗂️ **Grouped by department.** The department code is taken from the course code (for example `CPT_101_001` → `CPT`).
- ⚡ **Fast and polite.** Up to 12 requests run at once, with automatic slow-down and retry when Brightspace asks.
- 📥 **Review, then download.** Results show on the page first, with CSV or Excel downloads.
- 👀 **Demo mode.** Open a file straight from your computer to preview it with sample data.

### ⚙️ Settings worth checking
Each file has a `CONFIG` block near the top of its script. Most defaults work anywhere, but these are specific to your institution:

| Setting | Found in | What to set |
|---------|----------|-------------|
| `requiredModules` / `forbiddenModules` | Template Audit, Dashboard | The top-level module names your course template requires or no longer allows |
| `instructorRoles` | Instructor Access, Tool Usage, At-Risk Radar, Dashboard | The classlist role name(s) your instructors use (default: `Instructor`, `Faculty`) |
| `studentRoles` / `usageStudentRoles` | Tool Usage, At-Risk Radar, Dashboard | The classlist role name(s) your students use (default: `Student`, `Learner`) |
| `excludeTerms` | At-Risk Radar, Dashboard | Words in the names of terms that never count against a student, such as sandbox or master-course terms (default: `Training`, `Master`) |
| `attendance.marks` | At-Risk Radar, Dashboard | The status symbols in your attendance schemes and what each is worth (default: `P` 100, `T` 50, `A` 0, `EX` 100) |
| `roles` / `enrollRoles` | Enrollment Batch, Dashboard | Your Brightspace role names, spelled exactly as they appear in Brightspace |
| `mailTo` / `enrollMailTo` | Enrollment Batch, Dashboard | Optional: who the Email button addresses |
| `passFailCourses` / `gradebookOnlyPrefixes` / `suCodes` | Department Grades, At-Risk Radar, Dashboard | Optional: course codes graded Successful/Unsuccessful, or that should show only a Gradebook link |

---

## ⭐ Department Tools Dashboard

**File:** `department-dashboard.html`

![Department Tools Dashboard](screenshots/department-dashboard.png)

### What it does
Puts **all 10 department tools on one page**. It scans your courses and terms **once** at the top, and every report below shares that scan, instead of each report scanning the same courses again.

### Use it for
- A one-stop page for deans and chairs at the start of every term
- Running several reports on the same set of courses without waiting for repeat scans
- Giving department leaders one link instead of ten

### How to use it
1. Pick your **Terms** at the top. The course list loads once.
2. Open any report, set its options, and click its **Run** button.
3. Results stay in place when you collapse and reopen a report, so nothing has to be run twice.

### Good to know
- Every tool below also works as its own standalone page. Use whichever fits your users.
- Reports share data where they can. For example, Copy Course Batch reuses the content scan from the Course Readiness Audit.
- A greyed-out Run button shows a tip explaining why (for example, "You must first select a term at the top of the page").

---

## Department Grades

**File:** `d2l_dean_grade_widget.html`

![Department Grades](screenshots/d2l_dean_grade_widget.png)

### What it does
Shows every **active course** in a department with the number of **at-risk** and **not-passing** students in each, grouped by department code.

### Use it for
- Spotting struggling sections early enough to help
- Giving deans and chairs a term-wide grade picture without opening every gradebook
- Seeing which courses haven't released final grades yet

### How to use it
1. Open the page and click **Reveal Grade Data**. Nothing loads until you ask, which keeps grades private on shared screens.
2. Review the totals at the top and the course-by-course counts below.

### Good to know
- Grades are calculated from graded work only, with exempt items excluded, using the same points-based method Brightspace uses.
- Items Brightspace flags as excluded but still counts (common with External Learning Tool items) are handled so the numbers match Brightspace.
- **Optional settings** in the `SITE` block: `passFailCourses` (graded Successful/Unsuccessful) and `gradebookOnlyPrefixes` (show a Gradebook link instead of counts).
- Can also be placed in a homepage widget with an `<iframe>`.

---

## Course Readiness Audit

**File:** `course-content-check.html`

![Course Readiness Audit](screenshots/course-content-check.png)

### What it does
Finds course sections with **nothing in the Content tool**.

### Use it for
- Catching empty courses **before students arrive**
- Following up with instructors who haven't built their course yet
- Checking that course copies actually landed

### How to use it
1. Pick one or more **terms**.
2. Choose your options (active sections only, or require at least one topic), then click **Run check**.
3. Filter by status, search, and download the results as Excel or CSV.

### Good to know
- A module with no topics counts as "has content" by default. Turn on **Require at least one topic** to count those as empty.
- Each course name links straight to its Content page.

---

## Course Template Audit

**File:** `course-template-audit.html`

![Course Template Audit](screenshots/course-template-audit.png)

### What it does
Checks each course's Content area for the **top-level modules your course template requires**, and flags **outdated modules** that shouldn't be there.

### Use it for
- Confirming every section follows your institution's template
- Finding courses still using an old template layout
- Quality reviews before the term starts

### How to use it
1. Pick one or more **terms**.
2. Enter the **Required top-level modules** and the **Modules that shouldn't be there** (type a name and press Enter).
3. Choose **Name matching**: "contains" or "exact."
4. Click **Run audit**, then filter and download the results.

### Good to know
- **Set your defaults:** edit `requiredModules` and `forbiddenModules` in the `CONFIG` block so the page opens with your template's module names.
- Optional skip rules: sections with no content, hidden modules, and high school sections (9th course-code character is `H`, off by default). Inactive sections are always skipped.
- No course content is read until you click **Run audit**.

---

## Attendance Check

**File:** `course-attendance-check.html`

![Attendance Check](screenshots/course-attendance-check.png)
*Shown inside the Department Tools Dashboard. The standalone page has the same options and results.*

### What it does
Scans each course's **Attendance** tool and reports whether it has **registers**, how many **sessions** each register has, and whether attendance is actually being **marked**.

### Use it for
- Finding courses that haven't set up attendance
- Checking that attendance is being taken, not just set up
- Supporting attendance or financial aid reporting requirements

### How to use it
1. Pick one or more **terms**.
2. Choose your options:
   - **Require at least one attendance session** counts a register with no sessions as empty.
   - **Require at least one session completed** checks for real P / A / T marks.
3. Click **Run check**, then filter, search, and download.

### Good to know
- Each status links to that course's Attendance tool.
- Courses with more than one register list each register and its session count.

---

## Last Date Instructor Accessed

**File:** `course-instructor-access.html`

![Last Date Instructor Accessed](screenshots/course-instructor-access.png)

### What it does
Reports the **last date each instructor accessed each course**, sorted into color-coded groups: **< 3 days**, **3–5 days**, **5–7 days**, and **> 7 days**.

### Use it for
- Making sure instructors are active in their online courses
- Following up on sections that haven't been visited
- Supporting regular and substantive interaction checks

### How to use it
1. Pick one or more **terms** and click **Run check**.
2. Click a color group to filter the list, or search by course, term, or instructor.
3. Download the results as CSV or Excel.

### Good to know
- **Set your instructor role:** edit `instructorRoles` in the `CONFIG` block to match your classlist role name (default: `Instructor` and `Faculty`).
- Handles large combined course shells by paging through the full classlist.
- ⚠️ Reading a classlist counts as **you** visiting that course, so **your own** "last accessed" date shows today. Every other instructor's date is accurate.

## Instructor Tool Usage

**File:** `course-tool-usage.html`

![Instructor Tool Usage](screenshots/course-tool-usage.png)

### What it does
Shows **how each instructor is using Dropbox, Discussions, Quizzes, and Grades** in their courses, and **how long they take to grade or give feedback**. For every course it reports what was due, what students turned in, what the instructor has evaluated, and the median feedback time.

### Use it for
- Seeing which courses are actively using each tool, and which aren't
- Spotting submissions that are **waiting to be graded**, and how long the oldest has waited
- Measuring **grading and feedback turnaround** across a department
- Supporting regular and substantive interaction reviews with real numbers

### How to use it
1. Pick a **Term**, then a **Department**. Optionally narrow to specific **Courses** or a **Faculty** member.
2. Click **Display courses**. Each course shows its instructor and how many Dropbox folders, discussion topics, quizzes, and grade items it has.
3. **Open a course** to see its students, submissions awaiting evaluation (and the oldest wait), student threads answered, instructor discussion replies, median feedback time, and the instructor's last activity. Each tool shows its items, how many have submissions, how many are evaluated, and its feedback time.
4. **Open a tool** to see each item's due date against when feedback was given.
5. Click **Load all details** to read every course at once, then download **CSV** or **Excel**.

### How feedback time is measured
Feedback time is the number of days from the **due date** (or the student's own submission, if that came later) to the instructor's **first grade or feedback** for that student. The tool shows the **median** and colors it:

| Color | Feedback time |
|-------|---------------|
| 🟢 Green | Within 3 days |
| 🟡 Yellow | 4 – 7 days |
| 🟠 Orange | 8 – 14 days |
| 🔴 Red | Over 14 days |

- Grades come from each grade item's **event log** (who graded and when), so only the **instructor's** work counts.
- Automatic grades (such as auto-graded quizzes) are labeled **Auto**, and system entries such as automatic zeros at the due date are left out.
- Only items students can see, and only students currently on the classlist, are counted. Withdrawn students are left out.

### Good to know
- **Set your roles:** edit `instructorRoles` and `studentRoles` in the `CONFIG` block to match your classlist role names.
- **Optional settings:** `turnaround` (the color ranges above), `systemUsers` (names in grade logs that are Brightspace itself, default `D2LSupport`), and `gradeTypes` (which grade item types count).
- Loading happens in three levels (course list, then a course, then a tool), so a whole department stays fast. **Speed** controls how many requests run at once.
- Also available inside the **Department Tools Dashboard**.

## Students At-Risk Radar

**File:** `course-at-risk-radar.html`

![Students At-Risk Radar](screenshots/course-at-risk-radar.png)

### What it does
Finds the **students who need help now**. For every student in the courses you pick, it checks four things in **each current course they're taking**:

1. **Current grade**: below the at-risk or failing cutoff
2. **Missing work**: past-due Dropbox folders, quizzes, and graded discussions with nothing turned in, plus 0s in the gradebook
3. **Attendance**: below the register's Cause for Concern percentage
4. **Last access**: hasn't opened the course in 7 days, or never has

Students are listed **lowest grade first**, so the people who most need someone to reach out are at the top.

### Use it for
- Early alerts and intervention before a student fails a course
- Advisors, success coaches, and chairs checking in with struggling students
- Spotting a student who is failing **several** courses, not just one
- Building an outreach list with names, Org Defined IDs, and emails

### How to use it
1. Pick a **Term** and a **Department**. Optionally narrow to specific **Courses** or a **Faculty** member.
2. Leave **Include each student's other current courses** checked to see every course the student is taking that you have access to. Courses outside your filter are tagged **Other**.
3. Click **Scan students**.
4. Click a summary tile (**Below the grade cutoff**, **2+ kinds of flag**, **Missing work**, **Attendance**, **Last access**) to filter the list. Click it again to clear.
5. **Open a student** to see each course's instructor, grade, missing items, attendance, and last access. Every badge links to the right place in Brightspace (gradebook, Dropbox folder, quiz, register, or classlist).
6. Click the student's name or email to send them an email, or download **CSV** or **Excel** (Excel has a Students sheet and a Courses sheet).

### How students are flagged
| Flag | Default rule | Setting |
|------|--------------|---------|
| 🔴 Failing | Current grade below **60%** | `grade.failing` |
| 🟠 At risk | Current grade below **70%** | `grade.atRisk` |
| 📝 Missing work | **2 or more** past-due items with nothing turned in | `missingMin` |
| 📅 Attendance | Below the register's Cause for Concern %, or **85%** if none is set, after at least **3** marked sessions | `attendance` |
| 💤 Last access | **7 days** or more since the student opened the course | `inactiveDays` |

- **The current grade uses the same math as Department Grades:** points or weighted gradebooks, dropped grades, bonus items, and exemptions. A grade only counts once at least **15%** of the course has been graded (`grade.minGradedShare`), so early-term grades don't trigger false alarms.
- **Missing work only counts items that affect the final grade.** A 0 on something the student actually turned in is treated as a grade, not missing work.
- By default, only students below the grade cutoff are listed, and their other flags still show (`onlyGradeFlagged`). Set it to `false` to list every flagged student.

### Good to know
- **Set your roles and terms:** edit `instructorRoles`, `studentRoles`, `excludeTerms`, and `attendance.marks` in the `CONFIG` block. Optional: `suCodes` (Successful/Unsuccessful courses) and `gradebookOnlyPrefixes` (programs that show only a Gradebook link).
- Only course sections **in session today** are scanned. Courses in excluded terms never count against a student.
- Seeing a student's other courses requires permission to look up a user's enrollments. If your role doesn't have it, the radar shows only the courses in your filter and tells you so.
- Attendance and, on some sites, last access are read from Brightspace's own pages, only for students who will be listed, so large scans stay fast.
- Also available inside the **Department Tools Dashboard**.

---

## Copy Course Batch

**File:** `course-copy-batch.html`

![Copy Course Batch](screenshots/course-copy-batch.png)

### What it does
Copies one **model course** (or course template) into **many course offerings** in a single run.

### Use it for
- Loading a master course into every section of a course
- Setting up a new term's sections from a standard shell
- Replacing a manual one-at-a-time copy process

### How to use it
1. Pick a **term** and click **Display courses**.
2. Enter the **Source Model Course Org Unit ID**. The tool shows the model's name so you can confirm it.
3. Check the target courses (filter by department or search).
4. Click **Copy to Courses** and confirm. A progress window shows each course's status.

### Good to know
- ✅ **Only Display Course Offerings that do not contain content** is on by default, so you don't copy on top of finished work.
- ⚠️ A copy **adds** to existing content; it doesn't replace it. There's no undo.
- ⚠️ Stay on the page until every copy has finished.
- Copies run 3 at a time, and each course's status is tracked until it completes.

---

## Enrollment Batch CSV Builder

**File:** `course-enrollment-batch.html`

![Enrollment Batch CSV Builder](screenshots/course-enrollment-batch.png)

### What it does
Builds a ready-to-upload **ENROLL CSV** for Brightspace's **Bulk User Management (BUM)** tool. You pick the courses, enter the people, and choose their roles.

### Use it for
- Adding tutors, librarians, coaches, or TAs to many courses at once
- Preparing enrollment files without building a spreadsheet by hand
- Sending a clean file to your LMS team for upload

### How to use it
1. Pick a **term** and click **Display courses**.
2. Check a course, then type a **Username** and **Org Defined ID** and choose a **Classlist Role**.
3. Use **+** to add more people to the same course, or use **Fill selected rows** to apply a list of people to every checked course.
4. Click **Download CSV** (or **Email** to open a draft).

### Good to know
- **Set your roles:** edit `roles` in the `CONFIG` block. Role names go into the CSV exactly as written, so they must match Brightspace.
- CSV format, one line per person per course, no header row:
  ```
  ENROLL,Username,Org Defined ID,Role Name,Org Unit Code
  ```
- Rows missing information are outlined in red and block the download until fixed.
- Optional: set `mailTo` for the Email button, and `orgDefinedIdPattern` to check ID formats.
- This tool doesn't change anything in Brightspace. It only builds the file.

---

## Post News Batch

**File:** `course-news-batch.html`

![Post News Batch](screenshots/course-news-batch.png)

### What it does
Lets you write **one news item** (announcement) and post it into **many courses** at the same time.

### Use it for
- Department-wide announcements to every section
- Policy reminders, deadlines, or event notices
- Posting the same message without copying and pasting into each course

### How to use it
1. Pick a **term** and click **Display courses**, then check the target courses.
2. Enter a **Title**, optional **Start date** and **End date**, and write the message in the rich-text editor.
3. Post. Each course shows its own status.

### Good to know
- The editor includes formatting, colors, an HTML source view, and cleanup for text pasted from Word.
- Safe to re-run: courses that already have a news item with the same title are skipped, so nothing is posted twice.

---

<p align="center">
  Created by <strong>Jonathan Sorrenti</strong> · <a href="https://github.com/sponsors/jonsorr">❤️ Sponsor this project</a> · <a href="../README.md">Back to main README</a>
</p>
