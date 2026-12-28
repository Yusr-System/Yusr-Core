<!--
Optional branding: place the official Yusr logo at docs/assets/yusr-logo.png,
then uncomment the image below. No logo file is required to render this README.
<div align="center"><img src="docs/assets/yusr-logo.png" alt="Yusr logo" width="120"></div>
-->

<div align="center">

# Yusr | يُسر

### AI-Assisted Multi-Hospital Appointment Booking System

**One platform. Multiple hospitals. More organized appointments.**

نظام حجز المواعيد الطبية متعدد المستشفيات بمساعدة الذكاء الاصطناعي

![Project](https://img.shields.io/badge/Project-Graduation-0F766E?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Multi--Tenant-0F766E?style=flat-square)
![Booking model](https://img.shields.io/badge/Booking-Shift--Based-2563EB?style=flat-square)
![Development](https://img.shields.io/badge/Methodology-Iterative%20%26%20Incremental-7C3AED?style=flat-square)

![Flutter](https://img.shields.io/badge/Flutter-Mobile-02569B?style=flat-square&logo=flutter&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Backend-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Vapi](https://img.shields.io/badge/Vapi-Voice%20AI-0D9488?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD%20Plan-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**Hadhramaut University · College of Computers & Information Technology**

[Overview](#overview) · [Features](#core-capabilities) · [Architecture](#system-architecture) · [Booking lifecycle](#appointment-lifecycle) · [AI](#ai-assistant) · [Increments](#development-increments) · [Contributing](#development-workflow)

</div>

---

## Overview

**Yusr** is a unified healthcare appointment platform designed to connect account holders with multiple participating hospitals through a single digital experience.

The system makes it possible to discover hospitals, physicians, specialties, consultation fees and available working shifts, then book appointments for oneself or for another beneficiary. On the hospital side, Yusr supports reception operations, shift capacity, queue management, physician visits and administrative controls.

Unlike fixed time-slot booking systems, Yusr uses a **capacity-based working-shift model**. An appointment reserves capacity within a physician's shift, not an exact consultation minute. Online booking is free; the appointment is confirmed at reception after the beneficiary arrives and pays the consultation fee outside the platform.

> [!NOTE]
> Yusr is an academic graduation project. This README describes the approved system design and the implementation roadmap, not a claim that all features are already deployed or operational.

<details>
<summary><strong>نبذة عن المشروع باللغة العربية</strong></summary>

يُسر منصة رقمية موحدة تُسهّل الوصول إلى الخدمات الطبية وتنظيم حجز المواعيد عبر عدة مستشفيات. تتيح للمستخدم استعراض المستشفيات والأطباء والتخصصات ورسوم الكشف والمناوبات المتاحة، وحجز الموعد لنفسه أو لغيره، مع إدارة الحجز وإلغائه وإعادة جدولته وفق السياسات المعتمدة.

يعتمد النظام على المناوبات وسعتها الاستيعابية بدلًا من اختيار دقيقة محددة للكشف، ويظل الحجز الإلكتروني معلقًا حتى حضور المريض ودفع الرسوم يدويًا لدى الاستقبال. كما يدعم إدارة الطوابير والحالات، وآلية الثقة والقلوب للحد من إساءة استخدام الحجز، وعزل بيانات كل مستشفى ضمن بنية متعددة المستأجرين.

يوفر المشروع واجهات تقليدية للبحث والحجز، ويضيف مساعدًا ذكيًا نصيًا وصوتيًا بوصفه وسيلة مساندة، وليس بديلًا إلزاميًا عن الوظائف الأصلية للنظام.

</details>

### The problem

| Current challenge | Yusr's proposed solution |
| :--- | :--- |
| Medical service information is fragmented across hospitals. | A unified, searchable medical service directory. |
| Patients may face uncertainty about appointments and waiting. | Shift availability, appointment tracking and live queue information. |
| Fixed booking models may not fit actual hospital workflows. | Capacity-based shifts, reception confirmation and walk-ins. |
| Unattended bookings consume available capacity. | Trust-based booking limits, attendance credits and temporary local restrictions. |
| Hospital staff require independent administrative control. | Shared platform with hospital-level authorization and data isolation. |
| Some users need a more accessible interaction channel. | Optional AI assistance through in-app text and voice. |

## Core capabilities

| Capability | Planned functionality |
| :--- | :--- |
| Medical directory | Hospitals, specialties, departments, clinics, physicians, published fees and schedules. |
| Native search | Conventional hospital and specialty filters and physician search, independent of AI. |
| Account management | Registration, authentication, profile and authorized appointment history. |
| Electronic booking | Book for oneself or another beneficiary; cancel or reschedule under applicable policies. |
| Hospital operations | Reception check-in, walk-ins, shift capacity, queue management and visit completion. |
| Booking integrity | Trust-based limits, hospital-local hearts, ban handling, conflict detection and atomic capacity checks. |
| Administration | Hospital onboarding, staff roles, physician affiliations, fees, schedules, policies and absence exceptions. |
| Real-time updates | Appointment and queue updates through the planned SignalR integration. |
| AI assistance | Optional natural-language inquiries, authorized booking assistance and in-app voice interaction. |

### Scope boundaries

| In scope | Out of scope |
| :--- | :--- |
| Search, booking and appointment management | Online payments or in-system payment receipts |
| Operational medical service and shift data | Full EMR/EHR or clinical record management |
| Hospital reception, queues and staff administration | Medical diagnosis or treatment recommendations |
| Text and in-app voice AI assistance | Telephone-call AI services |
| Operational appointment history | Insurance, pharmacy and clinical billing workflows |

## System users

An **Account Holder** is the authenticated person who creates and manages an electronic booking. The **Beneficiary Patient** is the person receiving the medical service. They may be the same person, but the responsibility for an electronic booking remains with the account that created it.

| Actor | Main responsibilities |
| :--- | :--- |
| Guest | Browse public hospital, specialty, physician and service information; read-only access. |
| Account Holder | Search, book for self or others, manage own bookings and view permitted account status. |
| Receptionist | Confirm electronic bookings, register independent walk-ins, manage queues and late arrivals. |
| Physician | View authorized clinic visit information and record visit completion. |
| Hospital Administrator | Manage local staff, physicians' affiliations, fees, working shifts, absence exceptions and restrictions. |
| System Administrator | Manage the hospital registry, central medical catalog, central physician profiles, system policies and hospital administrators. |

## System architecture

Yusr uses a **shared-schema, multi-tenant architecture**: a central platform serves multiple hospitals through a shared PostgreSQL database, while hospital-scoped operations are logically isolated and authorized.

```mermaid
flowchart TB
    subgraph Clients["Client applications"]
        M["Flutter mobile app<br/>Guest and Account Holder"]
        W["Razor Pages web interfaces<br/>Hospital staff and administrators"]
    end

    subgraph Backend["ASP.NET Core backend"]
        API["Web API and application services"]
        AUTH["Identity, RBAC and<br/>tenant authorization"]
        DOMAIN["Booking, directory,<br/>queue and administration"]
        REAL["SignalR<br/>Real-time updates"]
        API --> AUTH --> DOMAIN
        DOMAIN --> REAL
    end

    M -->|"HTTPS"| API
    W -->|"Authorized requests"| API
    M <-->|"Live updates"| REAL
    W <-->|"Live updates"| REAL

    M -->|"Optional text / voice"| AI["Vapi + GPT<br/>AI assistant"]
    AI --> KB["Vapi query tools<br/>Published knowledge"]
    AI -->|"Structured tool calls"| API

    DOMAIN --> DB[("PostgreSQL<br/>Shared schema with tenant isolation")]

    classDef client fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E
    classDef application fill:#D1FAE5,stroke:#0D9488,color:#064E3B
    classDef intelligence fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef data fill:#F1F5F9,stroke:#64748B,color:#0F172A
    class M,W client
    class API,AUTH,DOMAIN,REAL application
    class AI,KB intelligence
    class DB data
```

### Multi-tenancy and identity

- Central identities are shared where appropriate; hospital-specific staff access is granted through memberships and roles.
- An authenticated identity alone does not authorize access to another hospital's information.
- A physician's central identity is distinct from their operational hospital affiliation, clinic and working schedule.
- Hospital-scoped requests must be validated against the authorized tenant context, not trusted merely because a hospital identifier was supplied by a client.

```mermaid
flowchart LR
    P["Central Person / User"] --> MEM["Tenant membership<br/>and assigned role"]
    MEM --> A["Hospital A<br/>Staff access"]
    MEM --> B["Hospital B<br/>Staff access"]
    P --> PROF["Central physician profile"]
    PROF --> AF["Hospital-specific<br/>physician affiliation"]
    AF --> SC["Clinic, fees and<br/>working shifts"]
    A --> DB[("Shared PostgreSQL")]
    B --> DB
    SC --> DB

    classDef tenant fill:#CCFBF1,stroke:#0F766E,color:#134E4A
    classDef central fill:#E0E7FF,stroke:#4F46E5,color:#312E81
    class A,B,AF,SC tenant
    class P,MEM,PROF central
```

> The diagrams are conceptual architectural views. The detailed class diagram, ERD, database diagram and table specifications in the project report remain the reference for physical schema, keys and cardinalities.

### Technology stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| Mobile | Flutter · Dart | Guest and account-holder application |
| Web | ASP.NET Core Razor Pages · HTML · CSS · JavaScript | Hospital staff and administrator interfaces |
| Backend | ASP.NET Core Web API · C# | APIs, business rules, authorization and services |
| Database | PostgreSQL | Relational storage and shared-schema multi-tenancy |
| Identity | ASP.NET Core Identity · JWT · RBAC | Identity, access and authorized tenant operations |
| Verification | WhatsApp OTP (registration and password recovery) | Planned account verification flows |
| Real-time | SignalR | Queue and appointment updates |
| AI | GPT · Vapi | Language understanding and in-app voice orchestration |
| Knowledge retrieval | Vapi Query Tools · Tool-Based RAG | Retrieval of published source information |
| Version control and planning | Git · GitHub · GitHub Projects | Code collaboration, issues, milestones and increments |
| Automation | GitHub Actions | Proposed build and test pipelines |

## Appointment lifecycle

Every electronic appointment starts as **Pending**. Independent walk-ins created by reception enter **Confirmed** directly. The system uses exactly seven approved appointment states; the starting point is not an additional status.

```mermaid
flowchart TD
    ONLINE(["Online / AI-assisted booking"]) --> P["Pending"]
    WALK(["Reception walk-in"]) --> C["Confirmed"]
    P -->|"Arrival + offline fee + reception confirmation"| C
    C -->|"Late arrival / queue handling"| L["Late Queue"]
    L -->|"Queue reinsertion"| C
    C -->|"Physician records visit completion"| D["Completed"]
    P -->|"Permitted cancellation"| X["Cancelled"]
    P -->|"Unattended at shift end"| N["No-Show"]
    C -->|"Unserved at shift end"| X
    P & C & L -->|"Physician unavailable"| A["Doctor Absent"]
    P & C & L -.->|"Hospital deactivated"| X

    classDef active fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef late fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef success fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef neutral fill:#F1F5F9,stroke:#64748B,color:#0F172A
    classDef warning fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
    class P,C active
    class L late
    class D success
    class X,A neutral
    class N warning
```

| State | Meaning |
| :--- | :--- |
| Pending | Free electronic booking waiting for arrival and reception confirmation. |
| Confirmed | Arrived and admitted to the queue, a reception-created walk-in, or a reinserted late appointment. |
| Late Queue | Temporary reception-managed queue state for late confirmed appointment handling. |
| Completed | Visit completed and recorded by the physician. |
| Cancelled | Cancelled under policy or resolved without service and without an attendance penalty. |
| No-Show | An unattended electronic Pending booking at the actual end of its working shift. |
| Doctor Absent | Affected appointment when the physician becomes unavailable; no attendance penalty. |

<details>
<summary><strong>Important booking and end-of-shift rules</strong></summary>

- **Capacity:** Pending, Confirmed and Late Queue bookings consume shift capacity until resolved.
- **Confirmation:** Physical arrival and manual payment at reception are operational prerequisites for confirming electronic bookings. Yusr does not record or verify financial transactions.
- **Walk-ins:** Reception records basic beneficiary details without requiring an account or automatically linking them to one. Walk-ins do not count toward personal booking limits, trust recovery or attendance penalties.
- **Conflicts:** Prevent the same beneficiary from booking the same physician in the same shift, using the available beneficiary identity information and validated shift-level rules.
- **Rescheduling:** The default maximum is one reschedule per booking; applicable limits and cutoffs are captured at creation. Availability, conflicts and local-ban eligibility must be rechecked before rescheduling.
- **Shift end:** Unattended electronic Pending bookings become No-Show. Unserved Confirmed bookings become Cancelled without penalty; unresolved Late Queue appointments are returned to Confirmed for cancellation without penalty.
- **Overnight shifts:** End-of-shift processing uses the actual end of the shift, not an assumed midnight boundary.
- **Hospital deactivation:** Block new bookings and cancel unresolved Pending, Confirmed and Late Queue appointments without attendance penalties.
- **Physician absence:** Mark affected appointments Doctor Absent without attendance penalties.
- **Concurrency:** Capacity allocation, booking limits and No-Show penalties must be protected against race conditions and repeated requests.

</details>

## Trust and attendance credits

An anti-abuse mechanism encourages responsible electronic booking without penalizing a patient for a hospital-side failure.

| Policy | Default design |
| :--- | :--- |
| Global trust | New accounts begin with `IsTrusted = false`. |
| Pending booking limit | Untrusted: **1**; trusted: **5** concurrent Pending bookings per hospital, subject to configured policy. |
| Attendance credits | **3 hearts per hospital**, not a shared national or platform balance. |
| Eligible No-Show | Deduct **1 heart** at the relevant hospital, once per appointment. |
| All credits exhausted | Apply a local ban (default **30 days**) and reset global trust. |
| Trust recovery | Restore trust through reception confirmation of a linked electronic booking after beneficiary arrival and offline payment. |
| Local ban resolution | Expiry or authorized manual lifting resets local lost credits under current policy; it does not itself restore global trust. |
| Exemptions | Walk-ins, Doctor Absent and cancellations of unserved confirmed/late appointments do not incur attendance penalties. |

```mermaid
flowchart LR
    H["3 hearts<br/>Hospital A"] -->|"No-Show"| H2["2 hearts"]
    H2 -->|"No-Show"| H1["1 heart"]
    H1 -->|"No-Show"| H0["0 hearts"]
    H0 --> B["Local restriction<br/>Default 30 days"]
    H0 --> T["Global trust reset<br/>IsTrusted = false"]
    B --> R["Expiry / authorized lifting"]
    R --> H

    classDef safe fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef warn fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef blocked fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
    class H,R safe
    class H2,H1 warn
    class H0,B,T blocked
```

A restriction at Hospital A does not independently ban booking at Hospital B. Global trust may affect booking limits across hospitals. Penalties and trust belong to the **creator account**, even when the beneficiary is a different person.

> [!IMPORTANT]
> The values above are defaults, not hard-coded constants. Where specified in the approved policies, the System Administrator may configure them and the Hospital Administrator may lift a local ban.

## AI assistant

The assistant is a complementary interface, not a replacement for the application's native search and booking functions.

Yusr separates **knowledge retrieval** from **authorized transactional execution**. Published hospital information may be retrieved using Vapi query tools. Live availability, queue information, account standing and booking operations must be obtained through backend APIs.

```mermaid
flowchart TD
    U["User message or voice input"] --> I["Vapi + GPT<br/>Understand intent"]
    I --> Q{"What does the user need?"}
    Q -->|"Published information"| K["Vapi Query Tools<br/>Tool-Based RAG"]
    K --> S["Grounded source information"]
    Q -->|"Live data"| R["Read-only backend tool"]
    Q -->|"Booking or other changes"| CF["Clarify details<br/>Request explicit confirmation"]
    CF -->|"Confirmed request"| T["Structured operation tool"]
    R --> V{"Backend<br/>authentication and authorization"}
    T --> V
    V -->|"Authorized"| B["Server-side business rules<br/>and current database state"]
    V -->|"Rejected"| E["Safe error / clarification"]
    B --> O["Actual operation result"]
    S --> F["Text or voice response"]
    O --> F
    E --> F

    classDef ai fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef valid fill:#CCFBF1,stroke:#0F766E,color:#134E4A
    classDef control fill:#FEF3C7,stroke:#D97706,color:#78350F
    class I,K,S,F ai
    class B,O valid
    class CF,V control
```

### AI boundaries

- Guests have read-only access to public information.
- Personal information and mutations require authorized, validated backend operations.
- Before a state-changing voice or text request, confirm the relevant hospital, clinic/physician, beneficiary, date and shift, and the intended action.
- Clarify ambiguous dialects, similar names and speech-recognition uncertainty rather than guessing.
- Static knowledge cannot establish live availability or whether a booking succeeded.
- No diagnosis, treatment recommendations or unsupported medical claims.
- Do not expose secrets or bypass tenant isolation through model-generated tool arguments.
- Use Vapi-hosted query tools and associated knowledge files in the current design; an independent vector database is not required for this increment.

## Development increments

The project adopts **Design Science Research (DSR)** for academic problem identification, artifact development and evaluation, alongside an **Iterative and Incremental Development** approach for software implementation.

The three increments below follow the project's approved development methodology (Table 1.1 of the project report). Each increment adds value to the previous one.

```mermaid
flowchart LR
    I1["Increment 1<br/>Core Platform"] -->|"Working core"| I2["Increment 2<br/>AI Integration"]
    I2 -->|"AI-assisted platform"| I3["Increment 3<br/>Integration and Evaluation"]
    I3 -->|"Validated deliverable"| OUT(["Graduation project<br/>prototype and evidence"])

    classDef stage1 fill:#D1FAE5,stroke:#0D9488,color:#064E3B
    classDef stage2 fill:#E0E7FF,stroke:#4F46E5,color:#312E81
    classDef stage3 fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    class I1 stage1
    class I2 stage2
    class I3,OUT stage3
```

| Increment | Main focus | Expected deliverable |
| :--- | :--- | :--- |
| **I1 — Core Platform** | Directory, identities, appointment booking and hospital operations | A functional conventional booking and hospital management platform |
| **I2 — AI Integration** | In-app text/voice assistance, retrieval and authorized tool calling | Working AI-assisted interaction on top of the validated core APIs |
| **I3 — Integration and Evaluation** | Full integration, security, performance, testing, evaluation and documentation | An integrated, evaluated graduation-project prototype |

### Increment 1 — Core Platform

<details open>
<summary><strong>Planned work packages and acceptance targets</strong></summary>

- [ ] Establish project structure, database migrations and foundational architecture.
- [ ] Implement central identity, authentication, roles and hospital memberships.
- [ ] Implement hospital, department, clinic and physician directory management.
- [ ] Implement conventional search, physician affiliations and capacity-based shifts.
- [ ] Implement booking, cancellation, rescheduling and beneficiary handling.
- [ ] Implement receptionist workflows, walk-ins, queues and physician visit completion.
- [ ] Implement trust, attendance credits, local bans and absence/deactivation handling.
- [ ] Integrate core mobile and web interfaces, real-time updates and baseline tests.

**Acceptance target:** A guest can discover services; an authenticated account holder can reserve a valid shift without using AI; hospital staff can process appointments within their authorized tenant; core lifecycle and anti-abuse rules pass acceptance tests.

</details>

### Increment 2 — AI Integration

<details>
<summary><strong>Planned work packages and acceptance targets</strong></summary>

- [ ] Define supported intents and the assistant's boundaries.
- [ ] Prepare and associate knowledge files with Vapi Query Tools.
- [ ] Implement in-app text and voice interaction with GPT and Vapi.
- [ ] Define secure backend tool contracts for read and write operations.
- [ ] Enforce clarification and confirmation of state-changing requests.
- [ ] Evaluate Arabic dialects, speech ambiguity and tool failure handling.
- [ ] Test guest restrictions, account authorization and tenant isolation.

**Acceptance target:** The user can complete an approved inquiry or supported booking workflow through the AI interface; the operation is executed through the same validated backend rules used by the conventional interface.

</details>

### Increment 3 — Integration and Evaluation

<details>
<summary><strong>Planned work packages and acceptance targets</strong></summary>

- [ ] Complete end-to-end mobile, web, backend, database and AI integration.
- [ ] Review access controls, data isolation and protection of sensitive data.
- [ ] Validate performance and concurrent booking behavior.
- [ ] Execute unit, integration, functional and end-to-end test suites.
- [ ] Compare AI-assisted interactions with conventional interfaces.
- [ ] Evaluate usability and document findings, limitations and improvements.
- [ ] Prepare deployment, user guidance, demonstration and final academic documentation.

**Acceptance target:** The integrated prototype passes the agreed acceptance scenarios and has reproducible technical and research evaluation evidence.

</details>

### Iterative work within each increment

```mermaid
flowchart LR
    PLAN["Plan"] --> DESIGN["Design"]
    DESIGN --> BUILD["Implement"]
    BUILD --> TEST["Test"]
    TEST --> REVIEW["Review and evaluate"]
    REVIEW -->|"Refine current work"| PLAN
    REVIEW -->|"Acceptance met"| NEXT["Integrate and deliver"]

    classDef loop fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E
    classDef done fill:#D1FAE5,stroke:#059669,color:#064E3B
    class PLAN,DESIGN,BUILD,TEST,REVIEW loop
    class NEXT done
```

**Increment vs. Sprint:** An increment represents a functional delivery stage. A sprint is a shorter, time-boxed iteration that can be used to implement part of an increment. Sprint dates and assignments should be managed in GitHub Projects once the team approves them.

## Project management

Use GitHub Projects as the team's shared source of truth for planned work, ownership, status and progress.

| Field | Recommended use |
| :--- | :--- |
| Status | Todo · Up Next · In Progress · In Review · Testing · Done |
| Assignees | The members responsible for implementation |
| Priority | Critical · High · Medium · Low |
| Size | XS · S · M · L · XL |
| Estimate / Estimated Hours | Expected effort in hours |
| Start Date / Due Date | Planned start and delivery dates |
| Increment | I1: Core Platform · I2: AI Integration · I3: Integration and Evaluation |
| Sprint | Time-boxed iteration if the team uses sprints |
| Labels | Classify work by component, e.g. backend, mobile, database, ai, security, testing, documentation |

Track the three increments as project field values; use milestones or sprints to organize delivery targets within them. Break work into independently reviewable Issues and attach acceptance criteria.

```mermaid
flowchart LR
    TD["Todo"] --> UN["Up Next"]
    UN --> IP["In Progress"]
    IP --> RV["In Review"]
    RV --> TS["Testing"]
    TS --> DN["Done"]
    RV -->|"Changes requested"| IP
    TS -->|"Test failed"| IP

    classDef todo fill:#F1F5F9,stroke:#64748B,color:#0F172A
    classDef doing fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef review fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    classDef tested fill:#D1FAE5,stroke:#059669,color:#064E3B
    class TD,UN todo
    class IP doing
    class RV,TS review
    class DN tested
```

| Transition | Responsibility |
| :--- | :--- |
| Todo → Up Next | Team leader / project coordinator prioritizes work. |
| Up Next → In Progress | Assignee begins implementation. |
| In Progress → In Review | Assignee submits work for review. |
| In Review → Testing | Reviewer accepts the work for validation. |
| Testing → Done | Authorized reviewer or tester confirms acceptance. |

Members with the appropriate Project access may update the board; the transitions above describe the team's proposed working agreement.

## Development workflow

The recommended contribution model is a protected `main` branch, a shared `develop` integration branch, and short-lived task branches. Finalize branch rules with the team before applying them.

```mermaid
gitGraph
    commit id: "Stable baseline"
    branch develop
    checkout develop
    commit id: "Integration setup"
    branch feature/booking
    checkout feature/booking
    commit id: "Implement booking"
    commit id: "Add tests"
    checkout develop
    merge feature/booking
    commit id: "Verify increment"
    checkout main
    merge develop tag: "Approved release"
```

### Contribution steps

1. Pick an assigned GitHub Issue and review its acceptance criteria.
2. Synchronize with the agreed integration branch.
3. Create a branch that identifies the task number and purpose.
4. Implement focused changes and appropriate automated tests.
5. Commit and push with meaningful messages.
6. Open a Pull Request and reference the Issue.
7. Address code review feedback and complete testing.
8. Merge only after the agreed checks and reviews; close the Issue after acceptance.

Example branch and commit naming:

```bash
git switch develop
git pull --ff-only
git switch -c feature/12-appointment-booking

git add .
git commit -m "feat(booking): validate shift capacity"
git push -u origin feature/12-appointment-booking
```

| Commit type | Purpose |
| :--- | :--- |
| `feat` | New functionality |
| `fix` | Bug fix |
| `refactor` | Internal restructuring |
| `test` | Tests |
| `docs` | Documentation |
| `ci` | Continuous integration configuration |
| `build` | Build dependencies or configuration |
| `chore` | Maintenance work |

Use `Refs #12` to reference an issue without closing it before acceptance. Use `Closes #12` only when automatic closure on merging into the default branch agrees with the team's review and testing process.

<details>
<summary><strong>Suggested Issue template</strong></summary>

```markdown
## Objective
What outcome should this issue deliver?

## Scope
- [ ] Implementation task
- [ ] Tests
- [ ] Documentation, where applicable

## Acceptance Criteria
- [ ] Expected behavior is verified.
- [ ] Validation and relevant security rules are satisfied.
- [ ] Reviewer approval is obtained.

## Dependencies
List related issues or blocking work.
```

</details>

## GitHub Actions and quality gates

Automation is intended to reduce repetitive work and enforce consistent quality. The diagram and table below describe **proposed workflows**; CI jobs and required checks must be configured in the actual repository before they are considered active.

```mermaid
flowchart TD
    PR["Push / Pull Request"] --> CI["GitHub Actions"]
    CI --> NET["Backend<br/>Restore, build, test"]
    CI --> FL["Mobile<br/>Analyze and test"]
    CI --> DB["Integration tests<br/>PostgreSQL test service"]
    NET --> G{"Quality checks"}
    FL --> G
    DB --> G
    G -->|"Failed"| FIX["Fix and rerun checks"]
    FIX --> PR
    G -->|"Passed"| REV["Reviewer approval"]
    REV --> MERGE["Protected branch merge"]
    MERGE --> REL["Build artifact / release<br/>when configured"]

    classDef blue fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef pass fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef fail fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D
    class CI,NET,FL,DB blue
    class REV,MERGE,REL pass
    class FIX fail
```

| Automation | Suggested trigger | Expected result |
| :--- | :--- | :--- |
| Backend CI | Relevant push or PR | Restore, build and run .NET tests |
| Mobile CI | Relevant push or PR | Flutter dependency resolution, analysis and tests |
| Integration CI | PR or manual run | Test against isolated PostgreSQL, verify migrations and business rules |
| Security checks | PR and scheduled workflow | Dependency/secret scanning where supported |
| Release pipeline | Approved release / deployment event | Versioned artifact and controlled deployment |
| Projects automation | Issue added, closed or reopened | Set the appropriate project status without bypassing acceptance |

> [!TIP]
> Configure required status checks only once the associated GitHub Actions jobs have run successfully. Do not mark a task Done merely because a commit was pushed or a pull request was opened.

<!--
After real CI workflows exist, optionally add live status badges to the header.
Replace OWNER, REPOSITORY and workflow filenames with verified values, for example:
[![Backend CI](https://github.com/OWNER/REPOSITORY/actions/workflows/backend-ci.yml/badge.svg)](https://github.com/OWNER/REPOSITORY/actions/workflows/backend-ci.yml)
[![Mobile CI](https://github.com/OWNER/REPOSITORY/actions/workflows/mobile-ci.yml/badge.svg)](https://github.com/OWNER/REPOSITORY/actions/workflows/mobile-ci.yml)
These are intentionally hidden until configured; a static technology badge is not a successful build indicator.
-->

## Security and system integrity

The backend is the source of truth for identity, tenant access, capacity, appointment states and anti-abuse policies. The AI agent and all client applications must use the same authorized business operations.

- Enforce authentication and role-based authorization on protected endpoints.
- Validate hospital context for every tenant-scoped query and mutation.
- Use transactions and database constraints to prevent overbooking and concurrent policy violations.
- Ensure booking retries and attendance deductions are idempotent where required.
- Use protected configuration for API keys, database credentials and third-party secrets; never commit them.
- Collect only the personal data necessary for appointment operations, and keep personal information out of test fixtures, logs, issues and public screenshots.
- Test blocked access across tenants, roles and unauthorized AI tool calls.
- Use HTTPS for deployed client and API traffic; review logging, backup and recovery before deployment.

### Evaluation and acceptance

| Area | Key scenario to verify |
| :--- | :--- |
| Booking capacity | Concurrent requests cannot exceed a working shift's capacity. |
| Lifecycle | Valid transitions work; terminal states and invalid transitions are protected. |
| Creator accountability | A beneficiary's No-Show affects only the responsible eligible creator and relevant hospital. |
| Attendance credits | No-Show deductions occur once; exemptions do not deduct credits. |
| Local restrictions | Hospital-local bans block prohibited actions at that hospital, not unrelated hospital operations. |
| Tenant isolation | A staff member from one hospital cannot access unauthorized records from another. |
| AI operations | Explicit confirmation, tool authorization, grounding and truthful error handling. |
| Usability | Compare task completion, interaction effort and usability of conventional and AI-assisted interfaces. |
| Performance | Evaluate response time and concurrent booking behavior against agreed targets. |

## Getting started

> [!NOTE]
> The exact repository structure, framework versions and setup commands should be finalized when the implementation scaffold is available. The following is a setup guide for the planned stack, not a claim that these directories or workflows already exist.

### Development environment

- Git
- A compatible .NET SDK for the selected ASP.NET Core target
- Flutter SDK and Dart tooling
- PostgreSQL
- Android development environment for mobile testing
- Vapi and an approved GPT provider configuration when working on Increment 2

### Local setup checklist

1. Clone the team's repository and check out the agreed development branch.
2. Identify the backend solution, mobile project and web application directories.
3. Configure a local PostgreSQL development database.
4. Add environment-specific settings using secrets or ignored local configuration files.
5. Run the reviewed database migrations.
6. Restore dependencies, build the backend and run its tests.
7. Run Flutter analysis and tests from the folder containing `pubspec.yaml`.
8. Start the API and connect the mobile/web clients using local development configuration.

Common commands, run from the corresponding initialized project directories:

```bash
# ASP.NET Core
dotnet restore
dotnet build
dotnet test

# Flutter
flutter pub get
flutter analyze
flutter test
flutter run
```

### Proposed repository layout

If the team adopts a single repository, one possible layout is:

```text
yusr/
├── backend/                # ASP.NET Core solution and tests
├── mobile/                 # Flutter application
├── docs/                   # Project and technical documentation
├── .github/
│   ├── workflows/          # Build and test automation
│   ├── ISSUE_TEMPLATE/     # Issue templates
│   └── pull_request_template.md
├── .gitignore
├── .editorconfig
├── CONTRIBUTING.md
└── README.md
```

If the project uses separate repositories, apply the relevant portions to each repository and keep a shared project board. Update this section as soon as the final layout is established.

## Documentation and academic context

The graduation project documentation is the authoritative reference for requirements, system models and research choices. Maintain approved versions of:

- Requirements and scope specification
- Use case diagram and scenarios
- Class diagram
- Entity-relationship diagram
- Physical database diagram and table specifications
- API contracts and system policies
- Testing and evaluation documentation
- Deployment and user guides
- Architecture decision records and changes agreed by the team

**Research approach:** Design Science Research (DSR)  
**Development approach:** Iterative and Incremental Development  
**Project:** Yusr — AI-Assisted Multi-Hospital Appointment Booking System  
**Institution:** Hadhramaut University, College of Computers & Information Technology, Department of Information Technology  
**Academic reference:** Project report, Chapters 1–3, December 2026 — especially Table 1.1 (development increments), Table 1.2 (technology stack), and the approved system models and rules.

## Contributing and project governance

- Keep issues and acceptance criteria understandable to the whole team.
- Use the agreed Git conventions, reviews and quality gates.
- Record decisions and scope changes in the project documentation rather than silently altering approved requirements.
- Use synthetic demonstration and testing data.
- Publish neither patient information nor confidential hospital operational data.
- Add a license or explicit distribution terms only after the team and institution approve them.

---

<div align="center">

**Yusr | يُسر**

Building a more accessible and organized appointment experience — one increment at a time.

[Back to overview](#overview) · [Development roadmap](#development-increments) · [Development workflow](#development-workflow)

</div>
