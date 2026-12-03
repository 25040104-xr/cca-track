# ccaTrack
Find a CCA, apply, and always know where your application stands.

C304 Cloud App Development · CA1 Frontend Prototype

---

## 1. Setup / Run Instructions

**Requirements:** Node.js (v18 or above) and npm

```bash
git clone https://github.com/25040104-xr/cca-track.git
cd cca-track
npm install
npm start
```

The app opens at `http://localhost:3000`.

- Use the **"View as Student / Exco"** switch in the top-right corner to change between the two user views. (Login will be added in CA2.)
- The student view is logged in as `stu-01`.
- The 3D illustrations and the Lato font load from the internet. Without internet, the app still works and shows normal emojis instead.
- CA1 has no backend, so new applications, status changes and notifications are kept in React state. They reset when the page is refreshed.

---

## 2. Problem Statement

After CCA Fiesta, RP students apply to CCAs through different channels, such as QR sign-up forms and SNApp. After applying, students often do not know the status of their application, when they will hear back, or whether they have been rejected. Replies also arrive through different channels (e.g. Outlook email or SNApp), so they are easy to miss.

Meanwhile, CCA excos manage applicants across scattered forms and apps, which makes it hard to follow up on time and keep applicants informed.

This is a real problem at RP's scale: RP has 11,587 full-time diploma students and 73 CCAs [1], and over 70 CCAs recruit at the same CCA Fiesta [2]. Students also tend to miss these replies: 72% of students in one study said they avoid emails from student organisations [3]. And waiting without a date is stressful, because not knowing an outcome is more stressful than knowing it [6]. See section 4 for our own data and the full references.

**ccaTrack** gives students one place to find CCAs, apply, and track every application. It gives excos one place to manage applicants and keep them updated.

**Why a web app?**
- Students and excos can open it in any browser, on a phone or a laptop, without installing anything.
- At CCA Fiesta, booths already use QR codes, so a QR code can link students straight to ccaTrack.
- Students and excos need to see the same, up-to-date application data. A web app with a shared backend (CA2) keeps one record of each application, instead of copies spread across forms, emails and chats.

---

## 3. Target Users & User Needs

| User | Goals | Pain points today |
|---|---|---|
| **Students** applying for CCAs | Find a suitable CCA, apply easily, know their application status and when to expect a reply | Status stuck at "Requested" with no timeline; replies come through different channels; no notification when rejected |
| **CCA excos** | Manage all applicants in one place, update status, inform applicants quickly | Applicants scattered across QR forms, SnApp and chats; hard to track who has been contacted |

**User stories**
- As a student, I want to browse, search and filter CCAs so that I can find one that suits me.
- As a student, I want to know what a CCA is like before applying so that I can decide if it fits me.
- As a student, I want to see the status of all my applications in one place so that I don't have to check different apps and emails.
- As a student, I want to know when to expect a reply so that I'm not left waiting with no information.
- As a student, I want to be notified when my application status changes.
- As an exco, I want to see all applicants and update their status so that applicants are kept informed.

---

## 4. Evidence & Market Comparison

### 4.1 Our own data (RP-specific)

- **First-hand experience:** A team member applied to Chinese Ensemble, which replied via Outlook email. Her applications to Student Council and Handball on SNApp have remained at "Requested", with no date, next step or expected reply time shown.
- **Planned validation:** Before CA2, we will survey RP students on whether they know their CCA application status, whether they were told when to expect a reply, and which channels replies came through. The results will guide which features we improve first.

### 4.2 The scale at RP

| Fact | Source |
|---|---|
| RP has **11,587 full-time diploma students** (as at 31 March 2024). | RP Annual Report 2023/24 [1] |
| RP offers **73 CCAs and 12 Interest Groups**. | RP Annual Report 2023/24 [1] |
| **Over 70 CCAs** recruited new members at the same event, CCA Fiesta (April 2026). | RP News [2] |

With thousands of students applying to dozens of CCAs in the same week, both students and excos have many applications to keep track of at once.

### 4.3 Supporting research, and the feature each one supports

| Finding | Source | ccaTrack feature |
|---|---|---|
| **72%** of students said they avoid emails from student organisations. Email use (12.1%) ranked behind social media (35.2%) and texting (50.2%). (315 students) | Bowling Green State University study, reported by Inside Higher Ed (2016) [3] | **In-app notification centre**: CCA replies do not depend on students reading email |
| **Nearly three-quarters** of students said they receive too many school communications; several said important updates get lost. (1,188 responses) | Georgia Gwinnett College Student Communications Survey (2026) [4] | **One place for all CCA updates**, with an unread badge |
| Mobile app inbox messages had an average open rate of **more than 22%**, compared with **5%** for simple push notifications. | Acoustic benchmark study, reported by Marketing Dive (2019) [5] | **Notification centre inside the app** (not just a one-off alert) |
| Not knowing an outcome is more stressful than knowing it: a **50%** chance of a shock was the most stressful, while 0% and 100% were the least. (45 volunteers) | de Berker et al. (2016), *Nature Communications*, UCL [6] | **Expected reply date** on every application |
| **59%** of workers said they rarely hear back after applying, and **33%** said they never do. (1,400+ US workers) | Monster poll (2024) [7] | **Status + next step** on every application |
| Candidates want a "progress bar", but only **4%** said they were given a link to check their status after applying. (183,000+ candidates) | Talent Board 2016 research, reported by LinkedIn (2018) [8] | **Status timeline** for each application |
| **58%** of candidates expect to hear back within a week or less. (1,500 candidates) | Greenhouse Candidate Experience Report, reported by HR Brew [9] | **Overdue alerts** for excos when the reply date has passed |
| NUS asks all applicants to list up to four achievements, **co-curricular activities** or similar. | NUS Office of Admissions [10] | CCAs matter for students' futures, so it matters that they get into the right one |
| MOE: "CCA is an important part of holistic development that contributes to students' mental well-being and resilience." | MOE Parliamentary Reply, 15 Oct 2024 [11] | Same as above |

*Note: [7], [8] and [9] are about job applications, not CCAs. We use them because "apply and never hear back" is well measured for jobs, and it is the same problem students describe with CCAs. Section 4.1 is our RP-specific evidence.*

### 4.4 What already exists, and how ccaTrack is different

| Existing option | What it does well | What is missing for this problem |
|---|---|---|
| **RP SNApp** [12] | Official RP app: timetable, CCA sign-up, school events, overseas trips | In our experience, a CCA application stays at "Requested" with no next step or reply date |
| **QR / Google / Microsoft Forms** | Quick for excos to set up | Students get no status after submitting; each CCA uses its own form |
| **Outlook email, Telegram, WhatsApp** | Fast messages | Updates are mixed in with other messages and easy to miss (see [3], [4]); nothing keeps a history |
| **Campus platforms such as CampusGroups** [13] | Club websites, events, ticketing, attendance, email builder | Built for running clubs and events, not for tracking each student's application through to a reply; not used at RP |

**ccaTrack's difference: it covers the gap between applying and hearing back, like a delivery app tracks a parcel.**

1. **A reply date, not just "Requested"**: every application shows its status, next step and *expected reply by* date, calculated from each CCA's typical reply time.
2. **One timeline for every CCA**: all applications and replies in one place, whichever CCA they are for.
3. **Accountability for excos**: overdue applicants are flagged and listed first, so nobody is forgotten.
4. **Every update reaches the student**: an exco status change automatically creates an in-app notification and adds a step to the student's timeline.
5. **Built for RP's CCA Fiesta**: RP's CCAs and categories, a beginner-friendly filter and a "fastest reply" sort.

### References

- [1] Republic Polytechnic (2024). *Annual Report 2023/2024: Facts & Figures.* https://www.rp.edu.sg/annual-reports/2023-2024/facts-figures
- [2] Republic Polytechnic (2026). *CCA Fiesta kicks off with over 70 clubs showcasing student life at RP.* https://www.rp.edu.sg/news/highlights/cca-fiesta-kicks-off-with-over-70-clubs-showcasing-student-life-at-rp/
- [3] Inside Higher Ed (2016). *Read and Unread* (study of 315 Bowling Green State University students). https://www.insidehighered.com/news/2016/03/02/study-explores-impact-social-media-texting-email-use
- [4] Georgia Gwinnett College (2026). *Student survey highlights need for smarter, more targeted communication.* https://www.ggc.edu/faculty-and-staff/inside-ggc/student-survey-highlights-need-for-smarter-more-targeted-communication
- [5] Marketing Dive (2019). *Study: Mobile app inbox messages outperform push notifications.* https://www.marketingdive.com/news/study-mobile-app-inbox-messages-outperform-push-notifications/561447/
- [6] UCL News (2016). *Uncertainty can cause more stress than inevitable pain.* https://www.ucl.ac.uk/news/2016/mar/uncertainty-can-cause-more-stress-inevitable-pain
- [7] Monster (2024). *Job Search Fatigue Poll.* https://www.monster.com/career-advice/research/job-search-fatigue-poll-2024
- [8] LinkedIn Talent Blog (2018). *5 Insights on How to Improve Your Candidate Experience.* https://business.linkedin.com/talent-solutions/blog/trends-and-research/2018/5-insights-on-how-to-improve-your-candidate-experience
- [9] HR Brew. *Recruiters ghosting surveys.* https://www.hr-brew.com/stories/recruiters-ghosting-surveys
- [10] NUS Office of Admissions. *Aptitude-Based Admissions.* https://www.nus.edu.sg/oam/admissions/aptitude-based-admissions
- [11] Ministry of Education Singapore (2024). *Co-Curricular Activities* (Parliamentary Reply). https://www.moe.gov.sg/news/parliamentary-replies/20241015-co-curricular-activities
- [12] Republic Polytechnic. *Mobile Apps.* https://www.rp.edu.sg/student/academic-matters/mobile-apps/
- [13] Ready Education. *CampusGroups.* https://www.readyeducation.com/campusgroups/next-level-student-engagement/

---

## 5. Features

**Student: Browse & Apply** *(Xinrui)*
- CCA directory listing 54 CCAs from RP's CCA page
- Search CCAs by name, filter by category and show beginner-friendly CCAs only
- Sort CCAs by name or by fastest reply time
- "No results" message with a Clear filters button when nothing matches
- CCA details page: About, What you'll do, training time, commitment, venue and reply time
- Application form with validation: Singapore phone number (8 digits, starting with 6, 8 or 9), experience level, reason (20–300 characters) and agreement checkbox; each error clears as the student fixes that field
- Submitting the form creates the application with an expected reply date (based on the CCA's reply time) and adds it to My Applications straight away
- Duplicate applications are blocked: the details page shows "Already applied · View status" and links to the existing application; a withdrawn application can be applied to again
- "CCA not found" message if a CCA does not exist

**Student: My Applications & Notifications** *(May)*
- My Applications: status, next step and expected reply date for every application, with summary counts, status filter and an overdue warning
- Application detail: status timeline, submitted answers and withdraw (with confirmation)
- Notification centre: unread / all filter, mark as read, mark all as read, open the related application
- Unread notification badge on the navbar
- A new application also creates a "received" notification

**Exco** *(Su)*
- Applicant list with status filter and "pending too long" alerts
- Applicant detail with status update and confirmation dialog
- Updating a status notifies the student
- Manage CCA information

**General**
- Responsive layout for desktop, tablet and mobile (☰ menu on small screens)
- Empty, error and "not found" states

---

## 6. Pages & Navigation Flow

```
Student view
  ├─ Explore CCAs ──→ CCA Detail ──→ Apply Form ──→ Submitted (expected reply date)
  │                       │                              │
  │                       └─ Already applied? ──┐        │
  │                                             ▼        ▼
  ├─ My Applications ──────────────→ Application Detail (status timeline)
  └─ Notifications ────────────────→ Application Detail

Exco view
  ├─ Applicants ──→ Applicant Detail ──→ Update status (student gets a notification)
  └─ Manage CCA
```

React Router is optional for CA1, so page switching is handled in `App.js` using state (`page` and `params`). A `navigate(pageName, params)` function is passed to every page as a prop, e.g. `navigate("ccaDetail", { ccaId: "cca-01" })`.

---

## 7. Component Tree

```
App                             (page, role, applications, notifications)
├── Navbar                      (role switch: student / exco, unread badge)
│
├── CCADirectoryPage            [A]
│   ├── SearchBar
│   ├── FilterBar
│   └── CCACard (×n)
│       ├── CCABanner
│       │   └── Emoji3D
│       ├── TagList
│       └── Emoji3D
├── CCADetailPage               [A]
│   ├── CCABanner
│   ├── TagList
│   └── Emoji3D
├── ApplyFormPage               [A]
│   └── FormField (×4)
│
├── MyApplicationsPage          [B]
│   ├── FilterBar
│   └── ApplicationCard (×n)
│       ├── Emoji3D
│       └── StatusBadge
├── ApplicationDetailPage       [B]
│   ├── Emoji3D
│   ├── StatusBadge
│   └── StatusTimeline
├── NotificationsPage           [B]
│   ├── FilterBar
│   └── NotificationItem (×n)
│       └── Emoji3D
│
├── ApplicantListPage           [C]
│   ├── FilterBar
│   ├── ApplicantRow (×n)
│   │   └── StatusBadge
│   └── EmptyState
├── ApplicantDetailPage         [C]
│   ├── StatusBadge
│   ├── StatusTimeline
│   ├── FormField (×3)
│   └── ConfirmDialog
└── ManageCCAPage               [C]
    ├── FormField (×n)
    ├── ConfirmDialog
    └── EmptyState
```
 
**Reusable components:** `SearchBar`, `FilterBar`, `FormField`, `TagList`, `CCABanner`, `Emoji3D`, `StatusBadge`, `StatusTimeline`, `EmptyState`, `ConfirmDialog`
 
**Folder structure**
```
src/
├── components/   reusable UI components
├── pages/        one file per page
├── data/         mock data (ccas, applications, notifications, students, currentUser)
├── services/     functions pages use to get data (will call the backend in CA2)
├── utils/        validation, creating applications, statuses, dates, category colours
├── styles/       page-specific styles
├── App.js        page switching + shared state
└── App.css       shared design system (colours, buttons, status badges, layout)
```
 
**How data is shared**
- `applications` and `notifications` are stored as state in `App.js` and passed to pages as props, so every page always sees the same, up-to-date data (lifting state up).
- The apply form calls `addApplication()` (passed down from `App.js`), which adds the new application and a "received" notification.
- My Applications, Notifications and the exco pages update the data immutably with `setApplications()` and `setNotifications()` (using `map` and spread).
- The navbar's unread badge is calculated in `App.js` from the same `notifications` state with `countUnread()`.
 
---
## 8. Mock Data & Planned Backend Entities

Mock data is stored in `src/data/` (`ccas.js`, `applications.js`, `notifications.js`, `students.js`, `trialSessions.js`). `stu-01` is the student we pretend is logged in (`data/currentUser.js`), and `TODAY` is fixed to 18 Nov 2026 in `utils/dates.js` so the overdue examples (`app-02`, `app-10`) always show the same way.

CCA data is read through `services/ccaService.js` (e.g. `getAllCCAs()`), and applications and notifications through `services/applicationService.js` and `services/notificationService.js`. These functions currently return the mock data. Applications and notifications start from the mock data and are then kept in `App.js` state, so changes made while using the app (applying, withdrawing, marking as read, updating status) show up on every page.

In CA2, the service functions will use `fetch()` to call our backend, pages will load the data with `useEffect`, and the mock data will become the starting (seed) data in the database.

**About the mock data:** the 54 CCA names and 6 categories are based on RP's actual CCA list. Descriptions, schedules, venues, tags, activities, reply times, students, applications and notifications are made up for the prototype.

| Entity | Fields |
|---|---|
| **Student** | id, name, email, course |
| **CCA** | id, name, category, emoji, imageUrl (optional), description, about, activities[], tags[], commitment, trainingSchedule, venue, responseDays |
| **Application** | id, studentId (FK), ccaId (FK), status, phone, experience, reason, appliedAt, updatedAt, nextStep, expectedReplyBy, history[] (status, date, note) |
| **Notification** | id, studentId (FK), applicationId (FK), message, read, createdAt |
| **TrialSession** | id, ccaId (FK), date, time, venue |

**Application status flow:**
`applied` → `trial-scheduled` → `trial-done` → `accepted` / `not-selected` (a student can also withdraw: `withdrawn`)

---

## 9. Planned API Endpoints (CA2)

| Method | Path | Purpose | Expected data |
|---|---|---|---|
| POST | `/api/auth/login` | Log in student or exco | Body: `{ email, password }` → `{ token, user, role }` |
| GET | `/api/ccas` | List CCAs (search/filter) | Query: `?category=Sports&search=ball` → `[CCA]` |
| GET | `/api/ccas/:id` | Get one CCA's details | → `CCA` (404 if not found) |
| PUT | `/api/ccas/:id` | Exco updates CCA info | Body: `{ description, trainingSchedule, responseDays }` |
| POST | `/api/applications` | Student applies to a CCA | Body: `{ ccaId, phone, experience, reason }` → new `Application`, also creates a "received" `Notification` (400 if invalid or already applied) |
| GET | `/api/applications/me` | Student's own applications | → `[Application]` |
| GET | `/api/applications/:id` | One application with status history | → `Application` |
| PATCH | `/api/applications/:id/withdraw` | Student withdraws an application | → updated `Application` (status `withdrawn`) |
| GET | `/api/ccas/:id/applications` | Exco views applicants | Query: `?status=applied` → `[Application]` |
| PATCH | `/api/applications/:id/status` | Exco updates status | Body: `{ status, nextStep, expectedReplyBy, note }` → updated `Application`, also creates a `Notification` |
| GET | `/api/ccas/:id/trials` | List trial sessions | → `[TrialSession]` |
| POST | `/api/ccas/:id/trials` | Exco creates a trial session | Body: `{ date, time, venue }` |
| GET | `/api/notifications/me` | Student's notifications | → `[Notification]` |
| PATCH | `/api/notifications/:id/read` | Mark a notification as read | → `{ read: true }` |
| PATCH | `/api/notifications/read-all` | Mark all notifications as read | → `{ updated: number }` |

**CA2 plan:** Node.js + Express backend with a database, login with student / exco roles, and automatic notifications when a student applies or an exco updates an application's status.

---

## 10. Team Contribution

| Member | GitHub | Role | Pages / components / features |
|---|---|---|---|
| Xinrui | 25040104-xr | A: Browse & Apply | CCADirectoryPage, CCADetailPage, ApplyFormPage, CCACard, CCABanner, Emoji3D, TagList, SearchBar, FilterBar, FormField, ccaService, validation.js, createApplication.js; App.js navigation and shared state, Navbar, App.css design system |
| May | maypoe82 | B: My Applications | MyApplicationsPage, ApplicationDetailPage, NotificationsPage, ApplicationCard, StatusBadge, StatusTimeline, NotificationItem, applicationService, notificationService, statuses.js, dates.js, mock data (applications, notifications) |
| Su | susabelthet | C: Exco Dashboard | ApplicantListPage, ApplicantDetailPage, ManageCCAPage, ApplicantRow, ConfirmDialog, EmptyState, students.js, trialSessions.js |

### Xinrui: Individual Contribution

**Contribution summary:** I built Part A, the student's browse-and-apply side of the app, and set up the shared structure as team leader:
- **Pages:** `CCADirectoryPage`, `CCADetailPage`, `ApplyFormPage`
- **Components:** `CCACard`, `CCABanner`, `Emoji3D`, `TagList`, `SearchBar`, `FilterBar`, `FormField`
- **Logic and data:** `services/ccaService.js`, `utils/validation.js`, `utils/createApplication.js`, `utils/categoryColors.js`, `data/ccas.js` (54 CCAs from RP's CCA page), `data/currentUser.js`
- **Shared structure:** project setup, page navigation and shared state in `App.js` (`navigate`, `addApplication`), `Navbar` with the student / exco switch, and the design system in `App.css`
- **Integration:** connected the Apply form to the shared application list so new applications appear in My Applications, and blocked duplicate applications

**React concepts used:** controlled form inputs with one `handleChange` for every field; validation that returns an `errors` object; state for search, filters and sorting; deriving the filtered and sorted list from state with `filter` and `sort`; passing functions as props (`navigate`, `onSelect`, `addApplication`); state lifted to `App.js`; lists rendered with `map`; conditional rendering (no-results, not found, already applied, success page, mobile menu).

**Code explanation video:** *(link)*. Topic: how the Apply form validates input and adds a new application to My Applications through `addApplication`.

**Improvement notes**

| Issue found | What I changed | Why |
|---|---|---|
| Submitted applications did not appear in My Applications. | The form now calls `addApplication()` from `App.js`, using the same format as `applications.js`, with an expected reply date from the CCA's `responseDays`. | Applying and tracking must be connected; that is the main purpose of ccaTrack. |
| Students could apply to the same CCA more than once. | The details page shows "Already applied · View status" and the form blocks a second application. Withdrawn applications can apply again. | Prevents duplicate applications for excos and points students to their existing one. |
| **Bug:** the page crashed when "Beginner-friendly only" was ticked and a CCA had no tags. | Missing tags are now treated as an empty list: `const tags = cca.tags \|\| [];` | Real data in CA2 may have missing fields, so the page should not crash. |
| On a phone, the navigation bar took up almost half the screen. | Added a ☰ menu for small screens, and the CCA grid changes from 4 columns to 3, 2 and 1. | Students often browse CCAs on their phones, e.g. at CCA Fiesta. |

**Commits / PRs:**
- [PR #1](https://github.com/25040104-xr/cca-track/pull/1): CCA mock data, service, CCACard and directory page
- [PR #3](https://github.com/25040104-xr/cca-track/pull/3): application form with validation *(the feature explained in my video)*
- [PR #9](https://github.com/25040104-xr/cca-track/pull/9): connect the Apply form to My Applications and block duplicate applications *(improvement after testing)*

**AI use:** Claude (AI) helped me plan the app structure and page flow, suggested and explained parts of the code, helped me find and fix bugs, simplify code to what we learned in class.

### May: Individual Contribution

**Contribution summary:** I built Part B, the student's tracking side of the app:
- **Pages:** `MyApplicationsPage`, `ApplicationDetailPage`, `NotificationsPage`
- **Components:** `ApplicationCard`, `StatusBadge`, `StatusTimeline`, `NotificationItem`
- **Logic and data:** `services/applicationService.js`, `services/notificationService.js`, `utils/statuses.js`, `utils/dates.js`, `data/applications.js`, `data/notifications.js`, `styles/myApplications.css`
- **Integration:** the "received" notification added in `addApplication` (`App.js`) when a student applies, and the unread badge in `Navbar`

**React concepts used:** `useState` (status filters, All / Unread filter, withdraw confirmation); state kept in `App.js` (`applications`, `notifications`) and passed down as props, including functions as props (`onSelect`, `onMarkRead`, `onOpen`); updating arrays with `map` and spread without changing the old state (withdraw, mark as read); lists rendered with `map` and `key`; `filter` for the status filters, counts and upcoming timeline steps; conditional rendering with `&&` and ternaries (empty states, overdue warning, withdraw confirmation, unread badge, "Now" tag).

**Code explanation video:** `May_Poe_Khitt_25038034.mp4` (about 3 min, included in my submission zip). Topic: `StatusTimeline`, which shows completed steps from `history` and works out the upcoming steps with `filter`.

**Improvement notes**

*Main improvement: notifications after applying (based on testing the whole flow)*

| Issue found | What I changed | Why |
|---|---|---|
| When we tested the whole flow, the student got no notification after applying. | Added `createNotification` to `notificationService.js` and called it in `addApplication` (`App.js`), so every new application adds a "received" notification with the expected reply date. | Students should get confirmation that their application was received and know when to expect a reply. |
| Unread updates could only be seen by opening the Notifications page. | Added an unread-count badge to the navbar, calculated from the same state with `countUnread`. | Students can see new updates from any page without checking Notifications every time. |

*Other improvements*

| Issue found | What I changed | Why |
|---|---|---|
| Bug found while testing: the Notifications page could crash if a notification's application could not be found. | `getCCAOfNotification` returns `null` when the application is missing, and `NotificationItem` shows a 🔔 instead. | Data may have missing records, both in mock data and in the real database in CA2, so the page should not crash. |
| An application id that does not exist made the detail page break. | `ApplicationDetailPage` shows "Sorry, this application could not be found" with a button back to My Applications. | Gives the student a clear way back instead of a blank or broken page. |
| Some of my code used things we had not learned yet, and there were test files outside CA1 scope. | Removed the tests and simplified the code to what we learned in class (PR #11). | Every team member should be able to explain all the code. |

**Commits / PRs:**
- [PR #7](https://github.com/25040104-xr/cca-track/pull/7): Part B pages (My Applications, Application Detail, Notifications) and mock data
- [PR #10](https://github.com/25040104-xr/cca-track/pull/10): improvements after testing (received notification, unread badge, Notifications page fix)
- [PR #11](https://github.com/25040104-xr/cca-track/pull/11): removed tests (not in CA1 scope), simplified code to lesson level, left `students.js` for Part C
- [PR #14](https://github.com/25040104-xr/cca-track/pull/14), [PR #15](https://github.com/25040104-xr/cca-track/pull/15), [PR #16](https://github.com/25040104-xr/cca-track/pull/16): README references, GitHub Insights screenshot, team names and app screenshots

**AI use:** Claude (AI) helped me test my pages, find bugs, merge my branch, draft this README section and the References, and prepare slides and speaker notes for my video. I reviewed everything, wrote the final script in my own words, and can explain all of my code.

### Su: Individual Contribution

**Contribution summary:** I built Part C, the exco side of the app:
- **Pages:** `ApplicantListPage`, `ApplicantDetailPage`, `ManageCCAPage`
- **Components:** `ApplicantRow`, `ConfirmDialog`, `EmptyState`
- **Data and styles:** `data/students.js`, `data/trialSessions.js`, `styles/exco.css`
- **Integration:** added the three exco pages to `App.js`. When an exco updates a status, the application is updated in the shared `applications` state and a notification is added to `notifications`, so the student sees it in My Applications and Notifications straight away.

**React concepts used:** state for filters, form values, errors and the confirm dialog; controlled forms with one `handleChange` for every field; validation that returns an `errors` object; updating arrays immutably with `map`, `filter` and spread; passing functions as props (`onSelect`, `onConfirm`, `onCancel`, `navigate`); lists rendered with `map`; conditional rendering (overdue alerts, empty states, reply date field only for in-progress statuses, confirm dialog, success messages).

**Code explanation video:** `Su_Sabel_Thet_StudentID.mp4` (about 3 min, included in my submission zip). Topic: how `ApplicantDetailPage` validates the status form, asks for confirmation with `ConfirmDialog`, then updates the application and notifies the student.

**Improvement notes**

| Issue found | What I changed | Why |
|---|---|---|
| While testing, I picked a past date for a reply date and it was accepted. The app uses a fixed date (18 Nov 2026) as "today", so dates that were already past in real life still counted as future. The date picker also let me choose any old date and only showed an error after submitting. | Added `min={TODAY}` to both date inputs so earlier dates are greyed out, and a hint showing which date the prototype treats as today. Kept the validation check as well. | Excos should not be able to give students a reply date that has already passed, and the hint removes the confusion about which date counts as today. |
| While testing the Applicants page, overdue applicants were mixed in with everyone else, so I had to scroll to find the urgent ones. | Sorted the list so overdue applicants always appear at the top, using `sort` with `isOverdue()`. | "Pending too long" is the main thing excos need to act on, so it should be the first thing they see. |
| The text, number and date inputs on my exco pages looked plain and small next to the styled dropdowns, and didn't turn red on errors. | Added styles in `exco.css` so these inputs match the rest of the form, including the blue focus outline and the red error border. | Consistent fields look more professional and make errors easier to notice. |

**Commits / PRs:**
- [PR #13](https://github.com/25040104-xr/cca-track/pull/13): Part C exco pages (Applicant List, Applicant Detail, Manage CCA), plus the improvements above

**AI use:** Claude (AI) guided me step by step while building Part C, suggested code, and helped me test and explain it. I tested every page myself, fixed the issues I found, and can explain all the code.

---

## 11. GitHub Repository & Commit Insights

**Repository:** https://github.com/25040104-xr/cca-track (lecturer added as collaborator)

![GitHub Insights - Contributors](docs/insights.png)

---

## 12. Screenshots

**CCA directory**

![CCA directory](docs/screenshots/01_directory.png)

**Filtered by category (Sports)**

![Filtered by category (Sports)](docs/screenshots/02_filtered.png)

**No-results state**

![No-results state](docs/screenshots/03_no_results.png)

**CCA details**

![CCA details](docs/screenshots/04_cca_detail.png)

**Form validation errors**

![Form validation errors](docs/screenshots/05_form_errors.png)

**Submission success**

![Submission success](docs/screenshots/06_success.png)

**"Already applied" button**

!["Already applied" button](docs/screenshots/07_already_applied.png)

**My Applications**

![My Applications](docs/screenshots/08_my_applications.png)

**Application details with status timeline**

![Application details with status timeline](docs/screenshots/09_application_detail.png)

**Notifications with unread badge**

![Notifications with unread badge](docs/screenshots/10_notifications.png)

**Exco: Applicant List**

![Exco: Applicant List](docs/screenshots/11_exco_applicants.png)

**Exco: Applicant Detail**

![Exco: Applicant Detail](docs/screenshots/12_exco_applicant_detail.png)

**Exco: Manage CCA**

![Exco: Manage CCA](docs/screenshots/13_exco_manage_cca.png)

**Mobile view**

![Mobile view](docs/screenshots/14_mobile.png)

---

## 13. AI Use & Credits

We used Claude (AI) to help brainstorm and refine our problem statement, plan the page flow, data entities and API endpoints, explain React concepts and the Git workflow, suggest and explain code, test the app and find bugs, and draft parts of this README. We reviewed and tested all AI-assisted work, and each member can explain the code in their own part.

**Credits**
- 3D illustrations: [Microsoft Fluent Emoji 3D](https://github.com/microsoft/fluentui-emoji) (MIT licence), loaded via the jsDelivr CDN
- Font: [Lato](https://fonts.google.com/specimen/Lato) from Google Fonts
- CCA names and categories: Republic Polytechnic's CCA page
