# Event catalogue: what Cadence already does that someone else could be told about

Research for [Catalogue the events Cadence already has](https://github.com/pdyck/cohort-005-project/issues/3), part of the [In-app Notifications map](https://github.com/pdyck/cohort-005-project/issues/1).

**Question.** What state changes in today's `app/` could each role want to hear about? This lists every write that **someone other than the actor** could care about, grouped by who would receive it. It is raw material only and makes **no recommendation** about which events should become Notifications.

**Method.** I read every `action` (and every loader that writes) under `app/routes/`, the services in `app/lib/`, and `app/db/schema.ts`. I found writes with `grep -n "\.insert(\|\.update(\|\.delete(\|intent ==="` and then read each call site. All paths are relative to the repo root. Line numbers are for commit `979e285` on branch `research/event-catalogue`.

---

## 1. Facts that shape the catalogue

These hold for every event below.

1. **There is no event or hook layer.** Writes are inline Drizzle calls inside each route's `action`. Only Refund Requests have a service module (`app/lib/refunds.server.ts`). That module's functions return an `Email` value, which the route then sends ([`app/routes/courses.$slug.refund.ts:63-75`](../../app/routes/courses.$slug.refund.ts), [`app/routes/admin.refunds.tsx:109-130`](../../app/routes/admin.refunds.tsx)).
2. **Email is the only outbound message today, and only for Refund Requests.** `sendEmail` uses Postmark when `POSTMARK_SERVER_TOKEN` is set and writes to `.outbox/` otherwise ([`app/lib/mailer.server.ts:4-7, 62-72`](../../app/lib/mailer.server.ts)). It has two callers: raising a Refund Request and deciding one. Both send only to the **buyer**. The enrollment "welcome email" is a stub: `if (sendEmail) { // Would send welcome email here }` ([`app/routes/courses.$slug.purchase.tsx:173-175`](../../app/routes/courses.$slug.purchase.tsx)), and the purchase flow passes `false` anyway (line 371).
3. **Refund issued / failed and Pending Refund do not exist in the code.** `GLOSSARY.md` defines Pending, Issued and Failed Refunds, but the `refunds` table has only `status ∈ {open, approved, declined}` plus `amountRefunded` ([`app/db/schema.ts:35-39, 236-262`](../../app/db/schema.ts)). No payment provider, webhook or payout code exists (a grep for `stripe|webhook|issued|failed refund` under `app/` finds nothing). Approval simply records `amountRefunded = amountPaid`, and the email says the money "is on its way back" ([`app/lib/refunds.server.ts:669-678, 756-761`](../../app/lib/refunds.server.ts)). Purchases have no payment step either: `createPurchase` is a plain insert ([`app/routes/courses.$slug.purchase.tsx:180-191`](../../app/routes/courses.$slug.purchase.tsx)). **Refund issued and Refund failed are therefore future events.** They are listed in §7.
4. **Roles in data.** `users.role ∈ {student, instructor, admin}` ([`app/db/schema.ts:11-15`](../../app/db/schema.ts)). `admin` means **Platform Admin**. There is no stored "Team Admin" role on the user. A Team Admin is:
   - the `purchases.userId` of a Team Licence, which is a Purchase that has `coupons` rows ([`app/lib/refunds.server.ts:83-90`](../../app/lib/refunds.server.ts)), and
   - a `team_members` row with role `admin`, created when the Team Licence is bought ([`app/routes/courses.$slug.purchase.tsx:210-220`](../../app/routes/courses.$slug.purchase.tsx)).

   `TeamMemberRole.Member` exists but nothing ever writes it. Students who claim Seats are **not** added to `team_members`.
5. **Seat = `coupons` row.** A Seat is claimed when `redeemedAt`/`redeemedByUserId` are set. It is ruled out by `refundedAt` ([`app/db/schema.ts:278-298`](../../app/db/schema.ts)).
6. **"Student questions" are top-level `comments` on a lesson.** Answers are replies one level deep (`parentId`). A question counts as "answered" when the course's Instructor or a Platform Admin has replied and that reply is not deleted ([`app/routes/instructor.questions.tsx:42-97`](../../app/routes/instructor.questions.tsx)). Nothing stores "answered". It is computed when the page is read.
7. **Who can act on a course.** The owning Instructor **or any Platform Admin** can use every course-editor intent ([`app/routes/instructor.$courseId.tsx:645-675`](../../app/routes/instructor.$courseId.tsx)). Platform Admins can also change any course's status from `/admin/courses` ([`app/routes/admin.courses.tsx:120-146`](../../app/routes/admin.courses.tsx)). So "the Instructor's own course was changed by someone else" is a real case.

---

## 2. Events whose receiver is a **Student**

| # | Event | Trigger (route / function) | Actor | Affected | Data at that point |
|---|---|---|---|---|---|
| S1 | **Refund Request approved** (Individual Purchase) | `admin.refunds.tsx` action, `intent=approve` → `approveRefundRequest` ([`app/lib/refunds.server.ts:614-690`](../../app/lib/refunds.server.ts)) | Platform Admin | Buyer (Student) | refundRequestId, purchase (amountPaid, courseId, buyer userId), optional `decisionNote`, approver id, `resolvedAt`. In the same transaction the buyer's Enrollment is deleted unless they also hold a Claimed Seat for that course (lines 650-666, ADR 0004). The buyer then becomes **Lapsed**: progress is kept (ADR 0001). The buyer is emailed today (fact 2). |
| S2 | **Refund Request declined** | `admin.refunds.tsx` action, `intent=decline` → `declineRefundRequest` ([`app/lib/refunds.server.ts:692-733`](../../app/lib/refunds.server.ts)) | Platform Admin | Buyer | refundRequestId, purchase, **required** `decisionNote`, decider id, `resolvedAt`. Nothing is revoked, and the buyer may raise a new request. Emailed today. |
| S3 | **Enrollment ended by Refund approval** | Side effect of S1 (`tx.delete(enrollments)`, [`app/lib/refunds.server.ts:658-665`](../../app/lib/refunds.server.ts)) | Platform Admin | Buyer | Same as S1. Listed separately because it is a distinct state change (loss of course access). |
| S4 | **Your question was answered** (reply by staff) | (a) `instructor.questions.tsx` action → `createComment(staffId, lessonId, questionId, body)` ([`app/routes/instructor.questions.tsx:188-225`](../../app/routes/instructor.questions.tsx)). (b) Lesson page `intent=create-comment` with `parentId` set, by staff ([`app/routes/courses.$slug.lessons.$lessonId.tsx:898-910`](../../app/routes/courses.$slug.lessons.$lessonId.tsx), `createComment` at 404-435) | Course Instructor or Platform Admin | Question author (`comments.userId` of parent) | New comment row (id, body, lessonId, parentId, userId). Parent comment (author). Course id/title/slug and instructorId through `getCourseForLesson` (lines 311-324 / [`instructor.questions.tsx:103-116`](../../app/routes/instructor.questions.tsx)). Path (a) is staff-only (`requireStaff`). Path (b) allows any enrolled user, so the actor's role must be checked to tell "answered" apart from a peer reply. |
| S5 | **Someone replied to your question** (peer reply) | Lesson page `intent=create-comment` with `parentId` ([`app/routes/courses.$slug.lessons.$lessonId.tsx:898-910`](../../app/routes/courses.$slug.lessons.$lessonId.tsx)) | Any user with content access (`requireContentAccess`) | Question author. Possibly earlier repliers in the same thread | As S4. |
| S6 | **Your comment was deleted by staff** | Lesson page `intent=delete-comment` → `deleteComment(id, userId, isStaff)` soft-deletes (`deletedAt`) ([`app/routes/courses.$slug.lessons.$lessonId.tsx:459-477, 927-944`](../../app/routes/courses.$slug.lessons.$lessonId.tsx)) | Course Instructor or Platform Admin (when they are not the author) | Comment author | Comment row (author, lessonId, body), actor id, `isStaff`. Self-deletes take the same path. Compare actor and author to tell them apart. |
| S7 | **Course you're enrolled in changed status** (archived / unpublished / re-published) | `instructor.$courseId.tsx` `intent=update-status` → `updateCourseStatus` ([`app/routes/instructor.$courseId.tsx:154-161, 695-698`](../../app/routes/instructor.$courseId.tsx)). `admin.courses.tsx` `intent=update-status` ([`app/routes/admin.courses.tsx:76-83, 141-144`](../../app/routes/admin.courses.tsx)) | Instructor or Platform Admin | Everyone with an Enrollment on the course (`enrollments.courseId`) | courseId, new status. The old status is **not** captured: the action does not read it before writing, though `course` is loaded first in the instructor route (line 662). Enrolled Students keep content access whatever the status, because `canViewContent` checks only enrollment and PPP ([`app/lib/access.server.ts`](../../app/lib/access.server.ts), `canViewContent: isStaff \|\| (enrolled && !ppp.blocked)`). New Purchases need `Published` ([`app/routes/courses.$slug.purchase.tsx:286`](../../app/routes/courses.$slug.purchase.tsx)). |
| S8 | **New content in your course**: lesson added | `instructor.$courseId.tsx` `intent=add-lesson` → `createLesson` ([`app/routes/instructor.$courseId.tsx:263-293, 753-764`](../../app/routes/instructor.$courseId.tsx)) | Instructor or Platform Admin | Enrolled Students | New lesson row (id, title, moduleId). courseId. A lesson is created with no content or video (`null, null`), and those are filled in later by S9. |
| S9 | **Lesson content changed** (video, text, duration, repo link) | `instructor.$courseId.lessons.$lessonId.tsx` `intent=update-lesson` → `updateLesson` ([`app/routes/instructor.$courseId.lessons.$lessonId.tsx:66-99, 207-225`](../../app/routes/instructor.$courseId.lessons.$lessonId.tsx)) | Instructor or Platform Admin | Enrolled Students. Especially those who completed the lesson (`lesson_progress`) | Updated lesson row, and which fields were passed. The previous values are not kept. |
| S10 | **Module added / lesson or module renamed, reordered, moved, deleted** | `instructor.$courseId.tsx` intents `add-module`, `rename-module`, `delete-module`, `rename-lesson`, `reorder-*`, `move-lesson`, `delete-lesson` ([`app/routes/instructor.$courseId.tsx:722-842`](../../app/routes/instructor.$courseId.tsx)) | Instructor or Platform Admin | Enrolled Students | Module/lesson ids and titles. Deletes are **hard deletes** (`deleteModule` removes all its lessons, lines 236-240; `deleteLesson` 304-306), so the deleted title is only available from the returned row. |
| S11 | **Quiz replaced or deleted** (your past attempts wiped) | `instructor.$courseId.lessons.$lessonId.quiz.tsx` `intent=save-quiz` (always deletes and recreates) and `intent=delete-quiz` → `deleteQuiz` hard-deletes every `quiz_attempts`/`quiz_answers` row ([`app/routes/instructor.$courseId.lessons.$lessonId.quiz.tsx:201-220, 386-430`](../../app/routes/instructor.$courseId.lessons.$lessonId.quiz.tsx)) | Instructor or Platform Admin | Students with attempts on that quiz, and enrolled Students in general | lessonId, the new quiz (title, passingScore, questions). Whose attempts were deleted is only knowable **before** `deleteQuiz` runs. |
| S12 | **Your account was changed by a Platform Admin** (name/email edited, role changed) | `admin.users.tsx` intents `update-user`, `update-role` ([`app/routes/admin.users.tsx:47-69, 119-130`](../../app/routes/admin.users.tsx)) | Platform Admin | The edited user (any role, so this also applies to Instructor and Team Admin) | userId, new name/email or new role. The old role is not read before the write. |

---

## 3. Events whose receiver is an **Instructor**

"Instructor" here means the course's owner, `courses.instructorId`.

| # | Event | Trigger | Actor | Affected | Data at that point |
|---|---|---|---|---|---|
| I1 | **New Enrollment via Individual Purchase** (also: a sale) | `courses.$slug.purchase.tsx` action, `intent=confirm-purchase` → `createPurchase` + `enrollUser` ([`app/routes/courses.$slug.purchase.tsx:366-373`](../../app/routes/courses.$slug.purchase.tsx)) | Student | Course Instructor | Purchase (id, userId, courseId, `amountPaid` after PPP, `country`), Enrollment (id, `enrolledAt`), course. The PPP price and tier are computed in the action (lines 361-364). |
| I2 | **New Enrollment via Claimed Seat** | `redeem.$code.tsx` action → `redeemCoupon` sets `redeemedAt`/`redeemedByUserId` and inserts an Enrollment ([`app/routes/redeem.$code.tsx:47-114, 185-209`](../../app/routes/redeem.$code.tsx)) | Student | Course Instructor | Seat (coupon id, teamId, purchaseId, courseId), Enrollment, claiming Student id. The Team Licence purchase is loaded at lines 84-88. |
| I3 | **Team Licence bought for your course** (a sale, no Enrollment yet) | `courses.$slug.purchase.tsx` action, team branch → `createTeamPurchase` ([`app/routes/courses.$slug.purchase.tsx:245-256, 375-379`](../../app/routes/courses.$slug.purchase.tsx)) | Student acting as Team Admin | Course Instructor | Purchase (total `amountPaid`, country), team, the generated Seats (`quantity`). |
| I4 | **Student asked a question** on your lesson | Lesson page `intent=create-comment` with **no** `parentId` ([`app/routes/courses.$slug.lessons.$lessonId.tsx:898-910`](../../app/routes/courses.$slug.lessons.$lessonId.tsx)) | Student (or any user with content access) | Course Instructor. Platform Admins see the same queue (I/P below) | Comment (id, body, lessonId, author). Course via `getCourseForLesson` (instructorId, title, slug). The unanswered-question queue excludes questions from the owning Instructor and from Platform Admins ([`app/routes/instructor.questions.tsx:63-70`](../../app/routes/instructor.questions.tsx)). |
| I5 | **Follow-up reply in a thread on your lesson** | Lesson page `create-comment` with `parentId`, by a non-staff user | Student | Course Instructor | As I4, plus parent. |
| I6 | **Question edited / deleted by its author** | `intent=edit-comment` (`updateComment` sets `editedAt`), `intent=delete-comment` ([`app/routes/courses.$slug.lessons.$lessonId.tsx:437-477, 912-944`](../../app/routes/courses.$slug.lessons.$lessonId.tsx)) | Student | Course Instructor (the question may vanish from or change in the queue) | Comment row before and after. |
| I7 | **Course rated / rating changed** | `courses.$slug.tsx` action → `rateCourse` inserts or updates `course_ratings` ([`app/routes/courses.$slug.tsx:330-366, 453-481`](../../app/routes/courses.$slug.tsx)) | Enrolled Student | Course Instructor | rating (1-5), courseId, userId. Whether it was new or an update (`existing`). Old value available before the update. |
| I8 | **Refund Request raised on your course** | `courses.$slug.refund.ts` action → `raiseRefundRequest` ([`app/lib/refunds.server.ts:357-410`](../../app/lib/refunds.server.ts)) | Buyer (Student or Team Admin) | Course Instructor (revenue at risk) | refundRequestId, purchase, `reason`, kind (`individual_purchase` / `team_licence`). |
| I9 | **Refund Request approved on your course** (Enrollment ended / Unclaimed Seats voided) | S1 / T2 path | Platform Admin | Course Instructor | As S1 / T2. |
| I10 | **Your course was changed by a Platform Admin** (status, title, description, price, PPP, sales copy, curriculum, lesson, quiz) | Any `instructor.$courseId*` intent or `admin.courses.tsx` `update-status` where actor ≠ `courses.instructorId` (fact 7) | Platform Admin | Course Instructor | Same data as S7-S11, plus the actor id. |
| I11 | **Lesson completed / quiz attempted by a Student** | Lesson page `intent=mark-complete` → `markLessonComplete` ([`app/routes/courses.$slug.lessons.$lessonId.tsx:218-243, 947-950`](../../app/routes/courses.$slug.lessons.$lessonId.tsx)). `intent=submit-quiz` → `computeResult` inserts `quiz_attempts` with `score`, `passed` (lines 531-643, 952-977). The loader also writes `in_progress` on every view (lines 733-736) | Student | Course Instructor | userId, lessonId, status/completedAt. Quiz score and pass/fail. **Course completion is not tracked**: `enrollments.completedAt` is read in several places but never written (grep finds only selects). |
| I12 | **Your role changed** | `admin.users.tsx` `update-role` (S12) | Platform Admin | The user (e.g. granted or removed Instructor) | userId, new role. |

---

## 4. Events whose receiver is a **Team Admin**

The receiver is the Team Licence buyer (`purchases.userId`), or equivalently the `team_members` admin of `coupons.teamId` (fact 4).

| # | Event | Trigger | Actor | Affected | Data at that point |
|---|---|---|---|---|---|
| T1 | **Seat claimed** | `redeem.$code.tsx` action → `redeemCoupon` ([`app/routes/redeem.$code.tsx:98-111`](../../app/routes/redeem.$code.tsx)) | Student | Team Admin | Seat (code, courseId, teamId, purchaseId), claimer id, `redeemedAt`, new Enrollment. Remaining Unclaimed Seats can be derived. **Side effect:** once any Seat is claimed the Team Licence can no longer be refunded (`seat_claimed`, [`app/lib/refunds.server.ts:243-246`](../../app/lib/refunds.server.ts); ADR 0003). |
| T2 | **Refund Request on a Team Licence approved** | `approveRefundRequest`, team branch: sets `refundedAt` on every Unclaimed Seat ([`app/lib/refunds.server.ts:626-646`](../../app/lib/refunds.server.ts)) | Platform Admin | Team Admin | As S1, plus the voided Seats. Emailed today. |
| T3 | **Refund Request on a Team Licence declined** | `declineRefundRequest` | Platform Admin | Team Admin | As S2. Emailed today. |
| T4 | **Approval refused because a Seat was claimed meanwhile** | `approveRefundRequest` returns 409 when `seats.some(isClaimed)` ([`app/lib/refunds.server.ts:629-636`](../../app/lib/refunds.server.ts)) | Platform Admin (attempt) | Team Admin (indirectly: the only way out is a decline) | Nothing is written. It is the result of a T1 that happened while the request was open. Listed because it links T1 to the Refund flow. |
| T5 | **Course behind your Team Licence changed** (status / content) | S7-S11 triggers | Instructor or Platform Admin | Team Admin (holds Unclaimed Seats for it) | As S7-S11. Look up Team Admins with `coupons.courseId` → `purchases.userId`. |

---

## 5. Events whose receiver is a **Platform Admin**

| # | Event | Trigger | Actor | Affected | Data at that point |
|---|---|---|---|---|---|
| P1 | **Refund Request opened** (new item in the review queue) | `courses.$slug.refund.ts` action → `raiseRefundRequest` inserts `refunds` with `status=open` ([`app/lib/refunds.server.ts:357-410`](../../app/lib/refunds.server.ts)) | Buyer (Student / Team Admin) | All Platform Admins (only they decide, per `GLOSSARY.md`) | refundRequestId, purchaseId, `reason`, `requestedAt`, kind, buyer, course. The review figures (Watched seconds, lessons completed, Seats claimed, rule breaks) come from `listRefundRequestsForReview` (lines 463-506). **Today the buyer gets a confirmation email, but no one on the admin side is told.** |
| P2 | **Refund Request decided by another Platform Admin** | S1/S2 path. The first decision wins and a second admin gets a 409 ([`app/lib/refunds.server.ts:587-595`](../../app/lib/refunds.server.ts)) | Platform Admin | Other Platform Admins | refundRequestId, decision, note, decider (`resolvedByUserId`). |
| P3 | **Open Refund Request's figures changed** (buyer kept watching; a Seat was claimed) | `api.video-tracking.ts` inserts `video_watch_events` ([`app/routes/api.video-tracking.ts:15-41`](../../app/routes/api.video-tracking.ts)). `mark-complete`. T1 | Buyer / claimant | Platform Admins reviewing | Figures are worked out live when read, not stored ("The figures are live, not a snapshot", [`app/lib/refunds.server.ts:457-462`](../../app/lib/refunds.server.ts)). There is **no write that marks the moment** a Watch Limit or `seat_claimed` rule is crossed. It would have to be detected. |
| P4 | **Student asked a question** (admins see every course's queue) | As I4 | Student | Platform Admins | As I4. The queue covers every course for admins ([`app/routes/instructor.questions.tsx:172-176`](../../app/routes/instructor.questions.tsx)). |
| P5 | **New course created** (as Draft) | `instructor.new.tsx` action → `createCourse` inserts with `status=draft` ([`app/routes/instructor.new.tsx:46-74, 112+`](../../app/routes/instructor.new.tsx)) | Instructor | Platform Admins | Course row (title, slug, instructorId, categoryId). |
| P6 | **Course published / archived / changed by its Instructor** | S7-S10 triggers | Instructor | Platform Admins | As S7-S10. |
| P7 | **New sale** (Individual Purchase or Team Licence) | I1 / I3 | Student / Team Admin | Platform Admins | As I1 / I3. |
| P8 | **New user signed up** | `signup.tsx` action inserts `users` with role `student` ([`app/routes/signup.tsx:76-81`](../../app/routes/signup.tsx)) | New user | Platform Admins | userId, name, role. |
| P9 | **Category created / renamed / deleted** | `admin.categories.tsx` intents `create`/`update`/`delete` ([`app/routes/admin.categories.tsx:167-228`](../../app/routes/admin.categories.tsx)). Delete is refused while any course uses the category (lines 120-130) | Platform Admin | Other Platform Admins. Instructors whose courses use a renamed category | Category id, name, slug. |
| P10 | **User's role or details changed by another admin** | S12 trigger | Platform Admin | Other Platform Admins | As S12. |

---

## 6. Writes with no one else to tell

These change state but affect only the actor, so they are not candidates by the GLOSSARY definition of Notification:

- **Profile edit** (name, bio) in `settings.tsx` ([`app/routes/settings.tsx:66-97`](../../app/routes/settings.tsx)). The new name does appear on comments that others see.
- **Lesson in-progress marker** written by the lesson loader ([`app/routes/courses.$slug.lessons.$lessonId.tsx:733-736`](../../app/routes/courses.$slug.lessons.$lessonId.tsx)) and raw **video watch events** (`api.video-tracking.ts`). These are the inputs to Watched and the Watch Limit (see P3).
- **Login, logout, dev user and country switching** (`login.tsx`, `api.logout.ts`, `api.switch-user.ts`, `api.set-dev-country.ts`).
- **Comment edits by the author** on comments that are not questions.

## 7. Glossary states with no trigger in code yet

These matter for the Notification choice, but nothing in today's code produces them:

| State | Glossary says | Code today |
|---|---|---|
| **Pending Refund** | Approved, money not yet confirmed as sent | Not modelled. Approval sets `amountRefunded` and nothing else follows ([`app/lib/refunds.server.ts:669-678`](../../app/lib/refunds.server.ts)). |
| **Issued Refund** | Money confirmed as sent | No payment integration (fact 3). |
| **Failed Refund** | Money couldn't be sent, request stays approved | No payment integration (fact 3). |
| **Refund window closing** | 14 calendar days from Purchase | Only checked when someone asks (`isWithinWindow`, [`app/lib/refunds.server.ts:52-64`](../../app/lib/refunds.server.ts)). There is no scheduler or job runner in the repo. |
| **Watch Limit reached** | Past this, no Refund | Only checked when someone asks (`findRuleBreaks`, lines 230-262). No write marks it. |
| **Course completed** | (Enrollment `completedAt`) | Column exists but nothing writes it (I11). |
| **Seat put on hold** | Unclaimed Seats can't be claimed while a Refund Request is open | Worked out when read (`getSeatAvailability`, [`app/lib/refunds.server.ts:111-121`](../../app/lib/refunds.server.ts)). It starts and ends with P1 and S1/S2/T2/T3. People holding an unclaimed Seat link are not known users, so they cannot be addressed. |

## 8. Summary by receiver

- **Student:** Refund Request approved or declined (and the resulting loss of Enrollment). Question answered or replied to. Comment removed by staff. Status or content of an enrolled course changed (lesson added or changed, curriculum changed, quiz replaced so attempts were wiped). Account or role changed by a Platform Admin.
- **Instructor:** New Enrollment (Individual Purchase or Claimed Seat). Team Licence sold. Question asked, followed up, edited or deleted. Course rated. Refund Request raised or approved on their course. Their course changed by a Platform Admin. Student completed a lesson or attempted a quiz. Their role changed.
- **Team Admin:** Seat claimed (which also makes the Team Licence non-refundable). Refund Request on the Team Licence approved (Unclaimed Seats voided) or declined. Course behind the licence changed.
- **Platform Admin:** Refund Request opened. Refund Request decided by another admin. Live figures on an Open Refund Request changed. Question asked on any course. Course created, published or archived. New sale. New signup. Category or user changed by another admin.

**Cross-cutting notes for the triggering-architecture decision.** These are observations, not recommendations.

- Every trigger is an inline write inside a route action.
- Only the refund service is transactional (`db.transaction`, [`app/lib/refunds.server.ts:621, 711`](../../app/lib/refunds.server.ts)). Its routes already send a message *after* the transaction returns, which is a natural seam.
- Several events need "before" data that the current code does not read, such as old status, old role, or whose quiz attempts are deleted.
- Several conditions are worked out only when read (answered, on hold, Watch Limit, refund window), so they have no write to hook into.
