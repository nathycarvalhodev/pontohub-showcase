[Português](README.md) | [English](README.en.md)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a8a,50:2563eb,100:7c3aed&height=220&section=header&text=PontoHub&fontSize=72&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Complete%20management%20of%20projects%2C%20clients%20and%20operations%20with%20automation%20and%20AI&descAlignY=58&descSize=17" width="100%" alt="PontoHub" />

![Screenshot of the system](print.png)


<br />

**One system to take care of the whole company: from the first contact with the client to delivery, finance, legal and the team.**

<br />

<a href="https://nathycarvalhodev.github.io/pontohub/"><img src="https://img.shields.io/badge/%E2%96%B6%20TEST%20NOW-open%20the%20demo-7c3aed?style=for-the-badge" alt="Test now" /></a>

<br /><br />

<img src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/API%20REST-2563eb?style=flat-square" alt="REST API" />
<img src="https://img.shields.io/badge/N8N-automations-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="N8N" />
<img src="https://img.shields.io/badge/AI-LLM%20in%20production-7c3aed?style=flat-square" alt="AI" />
<img src="https://img.shields.io/badge/76-pages-1e3a8a?style=flat-square" alt="76 pages" />

</div>

---

## 📖 Contents

1. [What PontoHub is](#-what-pontohub-is)
2. [Who it was made for](#-who-it-was-made-for)
3. [The problem it solves](#-the-problem-it-solves)
4. [Screenshot gallery](#-screenshot-gallery)
5. [Map of the areas](#️-map-of-the-areas)
6. [Detailed features by area](#-detailed-features-by-area)
7. [Step by step flows](#-step-by-step-flows)
8. [Results and impact](#-results-and-impact)
9. [Stack and technologies](#-stack-and-technologies)
10. [Architecture in plain language](#️-architecture-in-plain-language)
11. [My role in the project](#-my-role-in-the-project)
12. [How to test it](#️-how-to-test-it)
13. [Honest notes](#-honest-notes)
14. [About me](#-about-me)

---

## 🎯 What PontoHub is

Hi! I am Nathália Carvalho, a software engineer and junior fullstack developer, and this is PontoHub, the system I built and evolved while leading the automation and AI team at Territorialize, between August 2025 and May 2026.

Think of a company that sells technology and automation projects to several clients at the same time. It needs to sell, put together proposals, sign contracts, run projects, charge clients, pay the team, take care of legal matters and still not miss any deadline. Usually all of this is scattered across spreadsheets, WhatsApp, e-mail, notepads and people's heads.

PontoHub brings all of this together in one place. It has **76 pages** organized by company area, and each area talks to the others. The lead that the sales team registers becomes a proposal, the approved proposal becomes a contract, the signed contract becomes a project, the project generates tasks for the team, the tasks generate deliveries, and finance sees the money coming in and going out for each client. Along the way, automations and AI notify the right people at the right time, through the system and through WhatsApp.

> 💡 **In one sentence:** PontoHub is the company's operating system. If something important happened, it is recorded in it.

## 👥 Who it was made for

| Profile | What this person does in PontoHub |
|---|---|
| 💼 **Sales** | Registers leads, moves deals through the funnel, builds proposals, tracks goals and commissions |
| 🧑‍💻 **Developers and designers** | Receive tasks, work in sprints, update project progress |
| 🗂️ **Project managers** | Track deadlines, phases, risks and the team's workload |
| 💰 **Finance** | Controls revenue, installments, payroll, bonuses and pending items |
| ⚖️ **Legal** | Tracks client contracts and internal legal requests |
| 🌱 **People management** | Takes care of skills, evaluations, payroll and the team overview |
| 📈 **Leadership** | Sees executive dashboards, reports, QBR and quarterly planning |
| 🤝 **Customer success** | Tracks the health of the relationship with each client after delivery |
| 🙋 **End client** | Receives update forms, feedback forms and proposals to approve |

Each profile logs in with their own account and sees only what makes sense for their role. This is controlled by role based permissions, such as admin, manager, developer, designer, finance and sales manager.

## 😖 The problem it solves

Before a system like this, day to day life usually looks something like this:

- ❌ Sales closes a deal on WhatsApp and the technical team only finds out days later.
- ❌ The proposal sits in a lost version in e-mail and nobody knows which one counts.
- ❌ The project deadline is in a spreadsheet that only one person updates.
- ❌ Finance does not know which client has already paid and which one is late.
- ❌ The signed contract is in a folder that nobody can find.
- ❌ Leadership asks "how are we doing?" and each area answers something different.

PontoHub solves this by creating **a single source of truth**. Everyone looks at the same data, every change is recorded with date and owner, and automations take care of the notifications that used to depend on someone remembering to send them.

## 📸 Screenshot gallery

Before going into the details, see the system working. All the screens below use **sample data**, created only for the demo. No real client data appears here.

### 🏠 Dashboard: the summary of the day on a single screen

![PontoHub dashboard with tasks, active projects, leads, pipeline, deadline alerts and quick shortcuts](print.png)

*Caption: when a person logs in, they already see their pending tasks, the active projects, the leads in progress and the value of the sales pipeline. On the right side, alerts show what is late and needs attention first. Below are shortcuts to create a task, lead, project or event without hunting through menus. It is the screen that answers "what do I need to do today?" first thing in the morning.*

Notice that the menu on the left already tells the story of the system: general, executive and strategic, sales and the other company areas, all in the same place.

### ✅ Tasks: no task gets lost

![PontoHub task management in a kanban board, with columns for on hold, backlog, to do, in progress and in review](demandas.png)

*Caption: each task is a card with a linked project, deadline and owner. The cards move through the kanban columns, from "To Do" to "In Review", and you can switch to the list view when you prefer to see everything at once. At the top are search, filters, the high priority alert, the overdue items and the buttons for WhatsApp notifications and duplicate review.*

This is where day to day work gets an owner and a deadline. If something gets stuck, the task moves to the on hold column with the reason recorded, instead of disappearing in a conversation.

### 📁 Projects: each delivery with phase, progress and deadline

![PontoHub projects screen with sample project cards, status, priority, progress bar, deadline and responsible manager](projetos.png)

*Caption: each project becomes a card with client, status, priority, progress bar, period, days remaining and responsible manager. The tabs at the top separate projects, active phases, QA, requests, platforms, documents and cancelled items. Search and phase filters help find any delivery quickly, even with many projects running at the same time.*

Putting the three screens together, you can see the logic of PontoHub: the dashboard shows the overview, projects show the deliveries and tasks show each person's work. In the next sections I explain each area calmly.

## 🗺️ Map of the areas

| Area | Main pages | What it is for |
|---|---|---|
| 🏠 **Home and dashboards** | Dashboard, My Management, Executive, Executive Dashboard | View of the day, alerts, indicators and shortcuts |
| 📁 **Projects** | Projects, Project Management, Internal Projects, Portfolio, Roadmap, Sprints | Track each delivery from start to finish |
| ✅ **Tasks** | Tasks, My Dev | Organize work in kanban and list views |
| 🤝 **Clients** | Clients, Customer Success, Client Finance, Client Contracts | Complete history of each client |
| 💼 **Sales** | Sales, My Sales, Sales Dashboard, Sales Team, Proposal Management, Proposal Generator | Sales funnel, proposals, goals and commissions |
| 💰 **Finance** | Finance, Payroll, Platform Requests | Revenue, expenses, installments and payments |
| 👥 **People** | Team, People, People Overview, Skills, Tech Team Management | Team, skills and evaluations |
| ⚖️ **Legal** | Legal, Internal Legal, Client Contracts | Contracts and legal requests |
| 🤖 **Automations and AI** | AI Editor, Prompts, Lab, Diagnosis, Flowcharts, Journeys | AI applied to the company's real work |
| 📣 **Marketing with AI** | Marketing, Script, Pitch, Social, Design, Growth Tools | Content and growth with AI help |
| 📅 **Events and communication** | Events, Notifications, WhatsApp Reports, Support Tickets | Calendar, notifications and internal support |
| 📚 **Knowledge** | Documents, Glossary, Solutions by Segment, Audits | Internal wiki and standardization |
| ⚙️ **Administration** | Settings, Permissions, Project Type Settings, Quarterly Planning, QBR, Executive Reports | Access control and strategic view |

## ✨ Detailed features by area

### 🏠 Home and dashboards

The first screen a person sees already answers the most important questions of the day.

- 👋 Personalized greeting with a summary of your work.
- 📌 Your pending tasks and what is overdue.
- 🚨 Alerts for deadlines, pending payments and leads at risk.
- 📊 Project, sales and finance indicators in cards.
- 🔔 Recent notifications and team activity.
- ⚡ Quick actions to create a task, lead, project or event without hunting through menus.
- 📈 Executive dashboard with paused projects, general deadlines, completed MVPs and team workload, including a printable version.

### 📁 Projects

The heart of the system. Each project has an owner, client, phase, deadline and history.

- 🗂️ List and management view of all projects, with filters by status, client and owner.
- 🔄 Project phases with insights per stage, to know where things get stuck.
- 🛣️ Visual **roadmap** of what is coming next.
- 🏃 **Sprints** to organize work in short cycles.
- 🏠 **Internal projects**, for the company's own initiatives.
- 🎨 **Portfolio**, to present completed work.
- 🧩 Configurable project types, because not every project follows the same flow.
- 🔍 Project audits, with a personalized report and notification to those responsible.

### ✅ Tasks

A task is each piece of work that needs to be done. Here it never gets lost.

- 🃏 **Kanban** with drag and drop between status columns.
- 📋 **List view** for those who prefer to see everything at once.
- ➕ Quick creation with owner, deadline, priority and linked project.
- ⏸️ Record of the reason for a hold when something gets stuck, so the manager understands why.
- 🎉 Completion modal and automatic notification to whoever requested it.
- 🔁 Detection of duplicate tasks before creating repeated work.
- 🧑‍💻 **My Dev**, the developer's personal screen with what belongs to them.

### 🤝 Clients and customer success

- 👤 Complete client registration with history of projects, contracts and finance.
- 💚 **Customer success**, to track the health of the relationship after delivery.
- 💳 Finance per client, showing what was contracted, paid and what is pending.
- 📝 Public update form for the client to fill in themselves, with a token protected link.
- ⭐ Management feedback form to hear the client in a structured way.

### 💼 Sales

This is one of the most complete areas, because selling well needs process.

- 🎯 **Lead funnel** in kanban and table views, with drag and drop between stages.
- 🤝 **Deal funnel** with detailed cards for each opportunity.
- 👤 Complete lead record: timeline, notes, attachments, proposals, contracts, tasks, events and next action.
- 📥 Bulk lead import, with import history.
- 🔁 Finding and reviewing duplicate leads, with history of decisions.
- 🧊 View of cold leads and alerts for leads at risk or without a request.
- 📅 Sales calendar and activity log, with editing and reminders.
- 📄 **Proposal management** and **proposal generator**, including proposals under review.
- ✍️ Contract request directly from the deal, with upload of the signed contract.
- 🎯 Monthly goals, sales funnel chart, performance per person and sales pace.
- 💸 Commissions with projection, audit and detailed view per salesperson.
- 🏆 My performance, so each sales person can see their own numbers.
- 📚 Knowledge base, sales scripts and solutions by segment.
- 📉 Analysis of lost deals, with the reason for the loss recorded.
- 🩺 Diagnosis generator for the client, with a solutions map and report.
- 📊 Weekly executive sales report.

### 💰 Finance

- 📊 Financial dashboard with revenue and expense charts.
- 🧾 Transactions, payment plans and installments with details for each one.
- 📅 Monthly payments and one time payments, kept separate to avoid confusion.
- ⏳ Kanban of financial pending items and alert for pending payments.
- 👥 Team **payroll**, with bonuses and commissions.
- 🚗 Control of travel and reimbursements.
- 🖥️ **Platform requests**, to ask for access to paid tools with recorded approval. This is also the menu you can use to request access in the demo.

### 👥 People and skills

- 👥 Team registration with each person's role and permissions.
- 👀 People overview for managers to follow the team.
- 🧠 **Skills**: catalog of abilities, team heat map, specialists by topic, critical gaps and evolution over time.
- 📈 Profile comparison and upcoming evaluations.
- 🛠️ Management of the tech team and the sales team, each with its own view.

### ⚖️ Legal

- 📜 Client contracts with status, deadlines and attached documents.
- 🏛️ Internal legal for the company's own legal requests.
- 🔔 Automatic notifications when a contract is requested or is waiting for signature.

### 🤖 Automations, WhatsApp and Google integrations

This is where the part I like most lives, because it was where I led the team.

- 💬 **Integrated WhatsApp**: task completion notifications, event reminders, contract notifications and message reports.
- 📧 **Google integrations**: login with a Google account and connection with the Google services used in the company's day to day work.
- 🔗 **Automations with N8N**: flows that connect PontoHub to other tools, move data between systems and trigger messages without anyone needing to copy and paste.
- 🔔 Notifications inside the system for everything important, with their own center.
- 🎫 Internal support tickets, with a virtual assistant helping to open the right ticket.

### 🧠 Applied artificial intelligence

AI here is not decoration. It works inside the company's real flow.

- ✏️ **AI editor** with analysis panels, styles and text version history.
- 📄 **AI document analysis**, to summarize and extract what matters from long files.
- 🎬 **AI video analysis**, to pull insights from meeting recordings.
- 🗂️ **Prompt library**, so the team can reuse the commands that work.
- 🧪 **Lab**, a space to test new automation and AI ideas.
- 🩺 **Smart client diagnosis**, with radar, pain map and solutions report.
- 🔀 **Interactive flowcharts** and **journeys**, to draw processes and see bottlenecks.
- 🤖 **Virtual assistant** inside the system to answer questions and open tickets.

### 📣 Marketing and growth with AI

- 📝 **AI script** for videos and content.
- 🎤 **AI pitch** to build sales presentations.
- 📱 **AI social** for social media.
- 🎨 **AI design** and design products.
- 🚀 **Growth tools**, including language, speech and people management with AI support.
- 🎓 PontoHome experience, a presentation page for the company and its services.

### 📅 Events, documents and knowledge

- 📅 Events with creation, editing, details, recordings and notification to participants through WhatsApp. There is even a public events page.
- 📚 Documents with folders, note editor, saved links and visual references, like an internal wiki.
- 📖 Global glossary so everyone speaks the same language.
- 🧭 Solutions by market segment, so sales can sell with repertoire.
- 🔎 General audits with tracked items and notified owners.

### ⚙️ Administration and strategy

- 🔐 View permissions by role, so each person sees only what they should.
- ⚙️ General system settings and project type settings.
- 🗓️ Quarterly company planning.
- 📊 QBR, the quarterly results review with indicators.
- 📑 Executive reports so leadership decides with data, not guesswork.
- 🌙 Light and dark themes, because nobody deserves a white screen in the middle of the night.

## 🔄 Step by step flows

### 1️⃣ A task becoming a project

1. Someone identifies a need and creates a **task** with description, owner and deadline.
2. The task enters the **kanban** and the owner is notified.
3. If it is something bigger, the task becomes a **project request** and goes to management for analysis.
4. Once approved, the **project** is born with client, initial phase, team and deadlines.
5. The project is broken into **sprints** and new smaller tasks for each person.
6. Each completed task notifies whoever requested it, and progress appears on the dashboard.
7. In the end, the project goes into the **portfolio** and the quality audit.

### 2️⃣ A sales proposal from lead to contract

1. The lead arrives and is registered in the **sales funnel**, or imported in bulk.
2. The salesperson records activities, meetings and the **next action** in the lead record.
3. With the diagnosis ready, they use the **proposal generator** to build the proposal.
4. The proposal stays **under review**, with status visible to the whole sales team.
5. Did the client approve? The salesperson **requests the contract** directly from the deal.
6. Legal receives the notification, the contract is signed and the file returns to the system.
7. The sale generates a calculated **commission**, **installments** in finance and a new **project** for the technical team. All connected, without retyping anything.

### 3️⃣ An automation working on its own

1. Something happens in PontoHub, for example a task is completed.
2. The system triggers an event to the **automation flow in N8N**.
3. The flow decides who needs to know and builds the message.
4. The person receives the notification on **WhatsApp** and also in the notification center.
5. If it is a meeting, the event is already on the calendar with participants notified.
6. Everything is recorded, so it is possible to audit what was sent and when.

### 4️⃣ AI helping in real work

1. The person opens the **AI editor** or the document analysis.
2. They paste the text or send the file, and the AI returns analysis, summary or an improved version.
3. Good **prompts** stay saved in the library for the whole team to reuse.
4. In sales, AI helps with the **client diagnosis** and the solutions report.
5. In marketing, AI supports **script, pitch, social and design**.
6. The person always reviews before using it. AI speeds things up, people decide.

## 🌟 Results and impact

I will not invent a pretty number for this section. The impact of PontoHub shows up in the way the company works, and that is what can be stated honestly:

| Before, with everything scattered | With PontoHub |
|---|---|
| The task was requested on WhatsApp or in the hallway and got lost | ✅ **The task does not get lost.** It is born as a card with owner, deadline, priority and linked project, moves through the kanban and notifies whoever requested it when it is completed |
| Project in a spreadsheet, client in a notebook, proposal in e-mail and billing in another spreadsheet | ✅ **Project, client, sales and finance live in the same place.** The lead becomes a proposal, the proposal becomes a contract, the contract becomes a project and the installments appear in finance, without retyping the same information in each area |
| Each area answered "how are we doing?" with a different version of the truth | ✅ **Everyone looks at the same data.** Dashboard, deadline alerts and executive reports show the same operation to the team, to managers and to leadership |
| Notifications and reminders depended on someone remembering to send them | ✅ **Automations work in the operation.** N8N flows and notifications through WhatsApp and the notification center call the right person at the right time, when a task is completed, a contract is requested or an event is approaching |
| Text, document and diagnosis were made from scratch, every time | ✅ **AI works inside the real flow.** AI editor, document and video analysis, prompt library, client diagnosis and support in script, pitch, social and design speed up the work, with the person always reviewing before using it |

In practice, the result is an operation that can see itself: sales knows what it sold, the technical team knows what it needs to deliver, finance knows what comes in and what goes out, legal knows what still needs to be signed and leadership decides looking at the same panel everyone uses. Less rework, less lost information and less dependence on one person's memory.

> 💡 If you want to check this impact with your own eyes, open the [demo](#️-how-to-test-it) and go through the dashboard, the tasks and the projects. What is described here is what you will see by clicking.

## 🧰 Stack and technologies

| Layer | Technology | What I used it for |
|---|---|---|
| 🎨 Interface | **React 18** with **TypeScript** | Fast screens, reusable components and type safe code |
| ⚡ Build | **Vite** | Agile development and optimized build |
| 💅 Styling | **Tailwind CSS** with accessible components | Consistent blue and purple look, light and dark themes |
| 🧭 Routes | **React Router** | Navigation across the 76 pages with permission protected routes |
| 🔄 Data on screen | **React Query** | Cache, updates and query state without hacks |
| 📝 Forms | **React Hook Form** with **Zod** | Clear validation before saving anything |
| 📊 Charts | **Recharts** | Sales, financial and executive dashboards |
| 🃏 Drag and drop | **dnd-kit** | Task, lead and deal kanbans |
| 🔀 Flowcharts | **React Flow** | Interactive drawing of processes and journeys |
| 🗄️ Database | **PostgreSQL** | Company relational data with integrity |
| 🔌 Communication | **REST API** | Front-end talking to the back-end in a standardized way |
| 🔐 Access | Authentication with login and role based permissions | Each profile sees only what it should |
| 🤖 Automations | **N8N** | Flows between systems, notifications and integrations |
| 🧠 AI | **LLM in production** | Text, document and video analysis, diagnosis and content |
| 💬 Messages | **WhatsApp** | Notifications for team and clients |
| 🔗 Integrations | **Google** | Login and Google services in the workflow |
| 📄 Documents | PDF and spreadsheet generation | Proposals, reports and exports |

## 🏗️ Architecture in plain language

Think of PontoHub as a well organized house:

```text
┌─────────────────────────────────────────────────────────────┐
│  🖥️  SCREENS (React + TypeScript + Tailwind)                │
│  76 pages by area: projects, sales, finance...              │
└──────────────────────────┬──────────────────────────────────┘
                           │  REST API
┌──────────────────────────▼──────────────────────────────────┐
│  ⚙️  RULES AND ACCESS                                       │
│  Login, role based permissions, validations                 │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│  🗄️  DATABASE (PostgreSQL)                                  │
│  Clients, projects, tasks, contracts, finance...            │
└──────┬───────────────────┬───────────────────┬──────────────┘
       │                   │                   │
┌──────▼──────┐    ┌───────▼───────┐   ┌───────▼────────┐
│ 🤖 N8N      │    │ 🧠 AI (LLM)   │   │ 💬 WhatsApp and│
│ automations │    │ analysis and  │   │ 🔗 Google      │
│ and alerts  │    │ content       │   │ integrations   │
└─────────────┘    └───────────────┘   └────────────────┘
```

- The **screen** only takes care of showing and collecting information in a beautiful and fast way.
- The **API** is the standardized bridge between the screen and the data.
- The **PostgreSQL database** stores everything with relationships between things: project linked to client, installment linked to contract, task linked to owner.
- **Automations and AI** sit around it, reacting to what happens and helping people without blocking the main system.

## 👩‍💻 My role in the project

I am a software engineer and junior fullstack developer and, at Territorialize, from August 2025 to May 2026, I **led the junior automation and AI team**. On PontoHub, my work was:

- 🧭 Finding out with each area what needed to leave the spreadsheet and enter the system.
- 🎨 Building and evolving screens in React and TypeScript, from the dashboard to the sales funnel.
- 🔌 Connecting the front-end to the REST API and modeling the data in PostgreSQL.
- 🤖 Creating automation flows in N8N, including WhatsApp notifications.
- 🧠 Putting LLM based AI to work in production, in analysis, diagnosis and content.
- 👥 Guiding the junior team, reviewing deliveries and organizing priorities.
- 🔐 Taking care of role based permissions, so each area sees only what it should.

I am a junior and I say that with pride and honesty. At the same time, automation and AI in production is the area where I have advanced practical experience, because that is exactly what I did every day in that period.

## ▶️ How to test it

The easiest way is to open the public demo:

### 👉 [https://nathycarvalhodev.github.io/pontohub/](https://nathycarvalhodev.github.io/pontohub/)

1. Open the link above. The demo already comes with **sample data**, so you can click without fear.
2. Go through the **dashboard** to see the summary of the day and the alerts.
3. Enter **Projects** and **Tasks** and drag a card in the kanban.
4. Visit **Sales** and open a lead record to see the complete timeline.
5. Take a look at **Finance**, **Skills** and the **AI Editor**.
6. Want to request access to a platform or talk to me about the system? Use the **Platforms** menu, in Platform Requests, inside the demo itself.

> 🔒 The demo data is fictional and serves only for you to get to know the system. No real client data is published here.

To run the code locally:

```bash
git clone https://github.com/nathycarvalhodev/pontohub.git
cd pontohub
npm install
npm run dev
```

Then open the address Vite shows in the terminal. To generate the production version, use `npm run build`.

## 📌 Honest notes

- 🌱 This is a real work project, evolved over months with requests from several areas. It grew organically, and that shows in its size: there are 76 pages.
- 🧪 The public demo uses sample data. Some integrations that depend on private keys, such as real WhatsApp sends and production AI calls, are disabled in the public version for security.
- 🔐 No password, key or real client data is part of this public repository.
- 🛠️ Like every living system, there is always room to improve: broader automated tests, performance refinement on very large screens and even more internal documentation are on my list.
- 📊 I will not invent a pretty number here. What I can state is what you can see yourself by clicking through the demo and reading the code.

## 🙋 About me

<div align="center">

**Nathália Carvalho de Albuquerque**

Fullstack Developer, Automation, AI and Data

Biology and Science teacher, licensed by UERJ, Software Engineering student

<br />

<a href="https://www.linkedin.com/in/nathalia-carvalho-de-albuquerque"><img src="https://img.shields.io/badge/LinkedIn-connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/nathycarvalhodev"><img src="https://img.shields.io/badge/GitHub-nathycarvalhodev-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="mailto:nathycarvalhoflu@gmail.com"><img src="https://img.shields.io/badge/E--mail-nathycarvalhoflu@gmail.com-7c3aed?style=for-the-badge&logo=gmail&logoColor=white" alt="E-mail" /></a>

</div>

<br />

If you made it this far, thank you for visiting. 💙💜

PontoHub taught me that a good system is not the one with the most screens, it is the one that makes the whole company see the same truth and work without rework. If you want to talk about automation, AI in production or how I can help your team, message me on LinkedIn or through the Platforms menu in the demo.

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:2563eb,100:1e3a8a&height=110&section=footer" width="100%" alt="" />

**PontoHub, made with code, automation and AI by Nathália Carvalho**

</div>
