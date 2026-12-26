---
name: hrsd-playbook
description: >-
  Build a free HR Service Delivery (HRSD) module on Semantius. Use for
  requests to build an HRSD, HR help desk, HR case management or HR ticketing
  system, in any wording. Typical entities: HR Case, Department, Employee,
  Knowledge Article, HR Service, Reply Template, Assignment Rule, HR Team, HR
  Team Member, Location, Employee Journey, Journey Step, Journey Template,
  Journey Template Step, Form Answer, Form Question, Case Approval.
  Agent-first system of record: entities, relationships, roles, permissions,
  rules and business logic, from a data model driven by metadata.
---

# HRSD Playbook

Build a HR Service Delivery (HRSD) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- HR cases. Entities: HR Case, Department, Employee. Enums: Case Priority,
  Case Resolution Reason, Contact Channel, HR Case Category.
- HR knowledge base. Entities: Knowledge Article. Enums: Knowledge Category.

**Common:**

- HR service catalog. Entities: HR Service, HR Case. Enums: HR Case
  Category.
- Reply templates. Entities: Reply Template.
- Automatic case assignment. Entities: Assignment Rule, Department, HR Case,
  HR Service, HR Team, HR Team Member, Location. Enums: HR Case Category.
- Onboarding and offboarding. Entities: Employee Journey, Journey Step,
  Journey Template, Employee, Journey Template Step. Enums: Journey Type.
- Request forms per service. Entities: Form Answer, Form Question, HR Case,
  HR Service.
- HR teams. Entities: HR Team, HR Case, HR Team Member.
- Request approvals. Entities: Case Approval, HR Case.

**Also available:**

- Case tasks for several people. Entities: Case Task, HR Case.
- Employee files. Entities: Document Type, Employee Document, Employee.
- Employee relations cases. Entities: Employee Relations Case, Involved
  Person, Employee. Enums: Employee Relations Issue Type.
- Service level targets. Entities: Case Service Level, Service Level Target,
  HR Case, HR Service. Enums: Case Priority.
- More people on a case. Entities: Case Participant, Employee, HR Case.
- Case satisfaction ratings. Entities: Satisfaction Rating, HR Case.
- Content for selected employee groups. Entities: Employee Group,
  Announcement, Department, Employee, HR Service, Knowledge Article, Location.
- HR announcements. Entities: Announcement.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Policy acknowledgments. Entities: Employee, HR Policy, Policy
  Acknowledgment, Policy Version.
- Article feedback. Entities: Article Feedback, Knowledge Article.
- Article reviews. Entities: Article Review, Knowledge Article.
- Electronic signatures. Entities: Employee, Employee Document, Signature
  Request, Signer.
- Employee data changes. Entities: Employee, Employee Data Change.
- Letters from templates. Entities: Document Type, Employee, Employee
  Document, Letter Template.
- Related cases. Entities: Case Link, HR Case.
- Standard approval steps per service. Entities: Approval Step, Case
  Approval, HR Case, HR Service.
- Standard task lists per service. Entities: Case Task, HR Case, HR
  Service, Standard Task.
- Document requests to employees. Entities: Document Request, Document
  Type, Employee, Employee Document.
- HR chat conversations. Entities: Chat Conversation, Chat Message,
  Employee, HR Case.
- Working hours and holidays for targets. Entities: Case Service Level,
  Holiday, Location, Service Level Target, Working Hours Schedule.
- Disciplinary actions. Entities: Disciplinary Action, Employee.
- Documents sent to many employees. Entities: Distribution Recipient,
  Document Distribution, Employee, Employee Document.
- Exit interviews. Entities: Employee, Exit Interview, Leaving Reason.
- Leave of absence cases. Entities: Employee, Leave Case, Leave
  Certification, Leave Period, Leave Type.
- Workplace accommodations. Entities: Accommodation Request, Employee,
  Workplace Accommodation.
- Workplace investigations. Entities: Allegation, Employee, Employee
  Relations Case, Investigation Interview, Involved Person.
- Anonymous reports. Entities: Anonymous Report, Anonymous Report Message.
- Article translations. Entities: Article Translation, Knowledge Article.
- Document retention rules. Entities: Document Type, Employee Document,
  Retention Rule.
- Letter drafts and status. Entities: Employee, HR Letter, Letter
  Template.
- Satisfaction surveys. Entities: Employee, HR Case, Survey, Survey
  Answer, Survey Question, Survey Response.
- Shared task lists. Entities: Case Task, Standard Task, Standard Task
  List.
- Substitute approvers. Entities: Approval Substitute, Case Approval,
  Employee.
- Time spent on cases. Entities: HR Case, Time Entry.
- Legal holds. Entities: Employee, Employee Document, Legal Hold, Legal
  Hold Employee.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Core HR (Department, Employee, Location)
- Payroll (Department, Employee, Leave Type, Location)
- Benefits Administration (Department, Employee)
- Absence and Leave Management (Department, Employee, Location)
- Recruiting (Department, Employee, Location)
- IT Service Management (Department, Employee, Location)
- Learning Management (Department, Employee)
- Whistleblowing and Ethics Hotline
- Project Management
- Performance Management
- Time and Attendance (Employee, Leave Type)
- Employee Intranet

Similar products: Freshservice for Business Teams, Jira Service Management,
ServiceNow HR Service Delivery, UKG HR Service Delivery, Zendesk Employee
Service, Dovetail HR Service Delivery, Zoho People.

**Notes (modeling facts the build applies):**

- Employee Document records the date until which it must be kept and whether
  an open charge stops its deletion (personnel record retention law).
- Employee Document records the training provider, duration, core
  competencies and certification of a training record (California personnel
  file law).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `hrsd` ("HR Service Delivery") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Policy acknowledgments, Article feedback, Article reviews, Electronic
   signatures, Employee data changes and 22 more. Just ask if you want to
   see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (HR service catalog, Reply
   templates, Automatic case assignment, Onboarding and offboarding, Request
   forms per service, HR teams, Request approvals), and apply any feature
   choices already named in the request. Also available features (Case tasks
   for several people, Employee files, Employee relations cases, Service
   level targets, More people on a case, Case satisfaction ratings, Content
   for selected employee groups, HR announcements) are included only when
   the request or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "HR Service Delivery" with slug `hrsd`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
