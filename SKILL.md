---
name: hrsd-playbook
description: >-
  Build a free HR Service Delivery (HRSD) module on Semantius. Use for
  requests to build an HRSD, HR help desk, HR case management or HR ticketing
  system, in any wording. Typical entities: HR Cases, Departments, Employees,
  Locations, Knowledge Articles, Employee Journeys, Journey Steps, Journey
  Template Steps, Journey Templates, HR Services, Document Types, Employee
  Documents, Policies, Policy Acknowledgments, Response Templates, HR Team
  Members, HR Teams, Letter Templates, Employee Relations Cases, Involved
  Parties. Agent-first system of record: entities, relationships, roles,
  permissions, rules and business logic, from a data model driven by metadata.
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

- HR cases. Entities: HR Cases, Departments, Employees, Locations. Enums:
  Case Category, Case Channel, Case Priority, Case Resolution.
- Knowledge articles. Entities: Knowledge Articles. Enums: Article Category.

**Common:**

- Employee journeys. Entities: Employee Journeys, Journey Steps, Journey
  Template Steps, Journey Templates, Employees. Enums: Journey Type.
- HR service catalog. Entities: HR Services. Enums: Service Category.
- Employee documents. Entities: Document Types, Employee Documents,
  Employees.
- Policy acknowledgments. Entities: Policies, Policy Acknowledgments,
  Employees.
- Response templates. Entities: Response Templates.
- HR teams. Entities: HR Team Members, HR Teams.
- HR letters. Entities: Letter Templates, Document Types, Employee
  Documents, Employees.
- Employee relations cases. Entities: Employee Relations Cases, Involved
  Parties. Enums: Issue Type.

**Also available:**

- Request forms. Entities: Form Answers, Form Questions, HR Cases, HR
  Services.
- Case approvals. Entities: Case Approvals, HR Cases.
- Disciplinary actions. Entities: Disciplinary Actions, Employees. Enums:
  Corrective Action Type, Issue Type.
- Document signatures. Entities: Signature Requests, Signers, Employee
  Documents, Employees.
- Service level targets. Entities: Service Level Targets, HR Cases. Enums:
  Case Category, Case Priority.
- Audiences. Entities: Audiences, Departments, Employees, Knowledge
  Articles, Locations.
- Announcements. Entities: Announcements.
- Satisfaction ratings. Entities: Satisfaction Ratings.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Accommodation requests. Entities: Accommodation Requests,
  Accommodations, Employees.
- Article feedback. Entities: Article Feedback, Knowledge Articles.
- Case checklists. Entities: Checklist Steps, Checklist Templates.
- Workplace investigations. Entities: Allegations, Employee Relations
  Cases, Employees, Investigation Interviews, Investigations, Involved
  Parties.
- Document retention. Entities: Document Types, Employee Documents,
  Retention Rules.
- Routing rules. Entities: HR Team Members, HR Teams, Routing Rules.
- Case participants. Entities: Case Participants, HR Cases.
- Exit interviews. Entities: Exit Interviews.
- Business hours. Entities: Business Hours, Holidays, Service Level
  Targets.
- Article reviews. Entities: Article Reviews, Knowledge Articles.
- Document requests. Entities: Document Requests, Document Types, Employee
  Documents, Employees.
- Article translations. Entities: Article Translations, Knowledge
  Articles.
- Form I-9 records. Entities: Form I-9 Records.
- HR chat. Entities: Chat Conversations, Chat Messages.
- HR partner assignments. Entities: Departments, Employees, HR Partner
  Assignments, Locations.
- Journey phases. Entities: Employee Journeys, Journey Phases, Journey
  Steps, Journey Template Steps, Journey Templates.
- Satisfaction surveys. Entities: Survey Answers, Survey Questions, Survey
  Responses, Surveys.
- Approval delegations. Entities: Approval Delegations, Case Approvals.
- Article versions. Entities: Article Versions, Knowledge Articles.
- Document distributions. Entities: Distribution Recipients, Document
  Distributions, Employee Documents.
- Legal holds. Entities: Employee Documents, Employees, Legal Hold
  Custodians, Legal Holds.
- Vendor inquiries. Entities: Vendor Inquiries, Vendors.
- Deletion requests. Entities: Deletion Requests, Employee Documents.
- Time tracking. Entities: Time Entries.
- Interview templates. Entities: Interview Templates, Investigation
  Interviews, Investigations.
- Case targets. Entities: Case Targets, HR Cases, Service Level Targets.
- Policy versions. Entities: Policies, Policy Acknowledgments, Policy
  Versions.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Core HR (Departments, Employees, Locations)
- Payroll (Departments, Employees, Locations)
- Benefits Administration (Employees)
- Leave and absence management (Employees, Locations)
- Recruiting (Departments, Locations)
- IT Service Management (Departments, Employees, Locations, Vendors)
- Ethics and compliance hotline
- Employee engagement surveys
- Learning management (Employees)
- Internal communications

Similar products: Freshservice for Business Teams, Jira Service Management,
ServiceNow HR Service Delivery, Zendesk, Dovetail, UKG HR Service Delivery,
HappyFox.

**Notes (modeling facts the build applies):**

- Employees records the date employment ends (Form I-9 retention rule).
- Employee Documents records whether a document is on legal hold (federal
  discrimination charge rule).
- Policy Acknowledgments records the employee's signature (New York
  harassment policy law).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Employee data from the HRIS (Departments, Employees, Locations): Bring
  employees, departments and locations in from the HR information system on
  a schedule and keep them current.
- Cases from email (HR Cases): Turn an email to the HR mailbox into a case
  and add replies to it.
- Electronic signature service (Employee Documents, Signature Requests):
  Send documents to a signing service and bring back the signed copy.
- Cases from chat (HR Cases): Let employees open and follow a case from
  Slack or Microsoft Teams.
- Letter as PDF (Employee Documents, Letter Templates): Produce a finished
  PDF of a letter from its template and the employee's data.
- AI answers from articles (HR Cases, Knowledge Articles): Answer an
  employee's question from the published articles before a case is opened.
- Journey start from the HR system (Employee Journeys, Employees): Start
  an onboarding or offboarding journey when the HR information system
  reports a hire or a termination.
- Automatic closing of resolved cases (HR Cases): Close a resolved case by
  itself when the employee has not replied for a set number of days.
- IT ticket for a journey task (Journey Steps): Open a ticket in the IT
  service desk for an equipment or access task and bring back its status.
- Scheduled document disposal (Employee Documents, Retention Rules):
  Delete documents on a schedule when their retention period has ended and
  no hold applies.
- Actions in the HRIS from a case (Employees, HR Cases): Look up or change
  data in the HRIS while working on a case, such as a time off balance or a
  home address.
- Employment law content library (Knowledge Articles): Bring in ready-made
  employment law articles from an outside content provider and update them
  when laws change.
- Reports from an ethics hotline (Employee Relations Cases): Take over
  reports from an outside ethics hotline as employee relations cases.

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
   Accommodation requests, Article feedback, Case checklists, Workplace
   investigations, Document retention and 22 more. Just ask if you want to
   see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Employee journeys, HR service
   catalog, Employee documents, Policy acknowledgments, Response templates,
   HR teams, HR letters, Employee relations cases), and apply any feature
   choices already named in the request. Also available features (Request
   forms, Case approvals, Disciplinary actions, Document signatures, Service
   level targets, Audiences, Announcements, Satisfaction ratings) are
   included only when the request or questionnaire chooses them.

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

   Before that response, write `hrsd-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
