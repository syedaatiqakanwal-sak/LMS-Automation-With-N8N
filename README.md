# LMS Automation Workflow

An n8n automation workflow for the **Inspire London College (ILC) custom LMS platform**. It handles student account creation, course enrolment, instalment plan setup, assignment deadline configuration, and credential email delivery all driven by Google Sheets data.

---

## What It Does

This workflow automates the full onboarding pipeline for ILC's own LMS (not Moodle). It reads student records from Google Sheets, creates user accounts via the LMS REST API, enrols them in their courses, sets up payment instalment plans and assignment deadlines, and sends branded welcome emails with login credentials.

---

## Workflow Sections

### 1. User Create
Reads student records from a Google Sheet and creates accounts on the LMS via:
```
POST https://lms.inspirelondoncollege.com/api/ai/users/create
```
Sends student name, email, password, role ID, and learner ID. On success, marks the row as `User_Created: Created LMS` and stores the platform's internal `userId`.

### 2. User Enrol
For students who have been created (`User_Created = Created LMS`) but not yet enrolled:
- Looks up the matching course ID from a **CPD CourseIDs** mapping sheet
- Calls the LMS enrolment API:
  ```
  POST https://lms.inspirelondoncollege.com/api/ai/enrollments/enroll
  ```
- Updates the sheet with `Enroll Status: Done` on success

### 3. Instalment Plan Setup
After enrolment, sets up a payment instalment schedule for the student's course:
```
POST https://lms.inspirelondoncollege.com/api/ai/enrollments/setup/payments
```
Reads instalment plan data (amounts, dates) from the student sheet and submits it to the platform.

### 4. Assignment Schedule Setup
Configures assignment deadlines for enrolled students:
```
POST https://lms.inspirelondoncollege.com/api/ai/enrollments/setup/deadlines
```
Reads deadline/module data from the sheet and posts it to the LMS API.

### 5. Credential Emails
For students who are fully enrolled and haven't received a welcome email yet (`Email Sent` is blank):
- Builds a branded HTML email with login details (username, password, learner ID, portal link)
- Sends via SMTP from `admissions@inspirelondoncollege.co.uk`
- Marks the row `Email Sent: Sent`

### 6. Password & Learner ID Generator / Sender
A utility section that handles generating or re-sending credentials to students. Reads existing student records and dispatches credential emails for rows that meet the filter conditions.

---

## Trigger Schedule

| Trigger | Purpose |
|---|---|
| Schedule Trigger | User creation |
| Schedule Trigger 3 | User enrolment |
| Schedule Trigger 4 | Instalment / deadline setup |
| Schedule Trigger 5 | Credential email sending |

All triggers run on a **per-minute interval** by default.

---

## Services & Credentials Required

| Service | Usage |
|---|---|
| Google Sheets (Service Account) | Reading/writing student and course data |
| ILC LMS REST API | User creation, enrolment, plan/deadline setup |
| SMTP (ILC) | Sending welcome emails from ILC admissions address |

**LMS API Authorization:** Bearer token sent as `Authorization` header on all HTTP requests.

---

## Google Sheets Used

| Sheet | Purpose |
|---|---|
| Student data sheet | Main register with student info, status flags, and instalment data |
| ILC LMS Automation — CPD CourseIDs | Maps course names to LMS internal course IDs |

---

## Key Fields in Student Sheet

| Field | Description |
|---|---|
| `Email` | Student email / LMS username |
| `Password` | Login password |
| `LearnerID` | Unique learner identifier (e.g. `ILC40001`) |
| `FullName` | Student full name |
| `CourseFullName` | Course name (used to look up course ID) |
| `Student ID` | LMS internal user ID (returned after account creation) |
| `User_Created` | `Created LMS` / blank / `Failed` |
| `Enroll Status` | `Done` / blank |
| `Email Sent` | `Sent` / blank |

---

## How to Import

1. Open your n8n instance
2. Go to **Workflows → Import from File**
3. Select `LMSAutomation.json`
4. Configure credentials:
   - Google Sheets service account
   - SMTP account for ILC
5. Verify the LMS API bearer token in each HTTP Request node
6. Check the Course IDs mapping sheet is populated
7. Activate the workflow

---

## Notes

- The LMS API uses a static bearer token for authentication — update it in each HTTP Request node if the token is rotated
- All loop sections (Split in Batches) process students one at a time to avoid API rate issues
- Merge nodes are used throughout to keep original student data alongside API responses for sheet updates
- The workflow is designed to be idempotent: status fields (`User_Created`, `Enroll Status`, `Email Sent`) act as guards so records are never processed twice
