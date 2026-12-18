<div align="center">

# Dada Kingsley Oluwasanmi

### Full-Stack Software Developer · Backend Engineer

**React · Next.js · TypeScript · C# · ASP.NET Core · PostgreSQL**

*I build clear interfaces, secure APIs and dependable products, from the first idea to production.*

[![Portfolio](https://img.shields.io/badge/Portfolio-Explore-BAF56A?style=for-the-badge&logo=vercel&logoColor=111111)](https://kingsleydada-portfolio.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dada-kingsley-a0858637a)
[![Email](https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kingsleydada159@gmail.com)
[![X](https://img.shields.io/badge/X-@codekingz05-111111?style=for-the-badge&logo=x&logoColor=white)](https://x.com/codekingz05)

![Profile views](https://komarev.com/ghpvc/?username=King-web-cell-05&label=PROFILE%20VIEWS&color=80b65d&style=flat-square)

[About](#about) · [Flagship project](#flagship-project-fove-road-sense) · [Projects](#more-projects) · [Toolbox](#toolbox) · [Approach](#how-i-work) · [Contact](#lets-build-something)

</div>

---

## About

I'm **Dada Kingsley Oluwasanmi**, a full-stack developer who cares about software that is useful, secure and easy to maintain.

I work across the whole lifecycle. I turn ideas into interfaces, design APIs, model databases, build authentication and business rules, write automated tests and deploy to production.

| | |
|---|---|
| **Frontend** | React, Next.js, TypeScript, Tailwind CSS, responsive and accessible interfaces, installable web apps |
| **Backend** | C#, ASP.NET Core, REST APIs, authentication, authorization, background jobs |
| **Data** | PostgreSQL, SQL Server, Entity Framework Core, migrations, relational modelling |
| **Delivery** | Git and GitHub, Docker, Vercel, Render, Netlify, Supabase |
| **Interests** | System design, maps and location, simulation engines, security, performance |

> **My approach:** build interfaces people enjoy using, and systems other developers can trust.

---

## Flagship project: FOVE Road Sense

<div align="center">

**A live road hazard map and trip planner for Nigeria**

[![Live app](https://img.shields.io/badge/Live_app-foveroadsense.vercel.app-174C35?style=for-the-badge&logo=vercel&logoColor=B7F56A)](https://foveroadsense.vercel.app)
[![Website code](https://img.shields.io/badge/Website-Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/King-web-cell-05/fove-frontend)
[![API code](https://img.shields.io/badge/API-Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/King-web-cell-05/fove-backend)

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core_10-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core_10-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PWA](https://img.shields.io/badge/Installable_app-5A0FC8?style=flat-square&logo=pwa&logoColor=white)

</div>

Drivers report potholes, flooding, cracks and obstructions with a photo and an exact location. Before a trip, FOVE shows the route, the travel time, reported hazards on the way and the weather. During the trip it gives spoken warnings as you get close to a hazard. A review team checks every report, so the map always shows the difference between **reported**, **verified** and **resolved** hazards.

### What it does

| For drivers | For the review team |
|---|---|
| Live hazard map with filters by type, severity and stage | Review queue for new reports |
| Trip planner for car, bus, motorbike, bicycle and walking | Reviews that move a report from submitted to verified or resolved |
| Hazards and weather along the route and at the destination | User list with verified and unverified accounts |
| Turn-by-turn guidance with spoken hazard warnings | Suspending and restoring accounts |
| Hazard reports with photos, place search and GPS | Status emails to the person who reported |
| "Still there?" confirmations from other drivers | Admins can only be created on the server, never by signing up |
| Installable app with an offline page and launch screen | |

### Architecture

```mermaid
flowchart LR
  user["Driver<br/>browser or installed app"]

  subgraph vercel["Vercel"]
    web["Next.js website<br/>React · TypeScript · Leaflet"]
    proxy["Proxy<br/>adds a secret key"]
  end

  subgraph render["Render · Docker"]
    api["ASP.NET Core API<br/>Identity · EF Core · rate limits"]
  end

  subgraph supabase["Supabase"]
    db[("PostgreSQL")]
    files[("Private photo storage")]
  end

  subgraph outside["Outside services"]
    mail["Brevo<br/>email"]
    route["Valhalla<br/>routes"]
    weather["Open-Meteo<br/>weather"]
    places["Photon<br/>place search"]
    photos["Wikimedia<br/>place photos"]
  end

  tiles["OpenStreetMap<br/>map tiles"]

  user -->|pages| web
  user -->|/api requests and login cookie| proxy
  proxy -->|key and visitor address| api
  api --> db
  api --> files
  api --> mail
  api --> route
  api --> weather
  api --> places
  api --> photos
  user -.->|map pictures| tiles
```

The browser only ever talks to the website's own address. The website passes API requests on with a secret key, and the API refuses anything without it. That keeps the login cookie first-party and stops anyone from going around the website.

### How a report moves

```mermaid
flowchart LR
  A["Submitted"] --> B["Under review"]
  A --> C["Further inspection"]
  B <--> C
  A --> D["Verified"]
  B --> D
  C --> D
  D --> E["Work in progress"]
  E --> F["Resolved"]
  D --> F
  F -.->|road breaks again| D
  A --> G["Rejected"]
  B --> G
  C --> G
  G -.->|second look| B
```

A report is never shown as fact until a reviewer verifies it, and FOVE never claims that a road is safe. It only says when no hazards have been reported.

### Engineering highlights

- **Secure sessions:** HttpOnly cookies from ASP.NET Core Identity instead of tokens kept in the browser. Every session is checked against the database again every minute.
- **Server-side authorization:** every endpoint needs a signed-in user unless it is marked public, and a test fails if a new public endpoint appears.
- **Careful with secrets:** email verification and reset codes are stored only as keyed hashes. Secrets live in configuration, never in code.
- **Security audit:** I reviewed the code for broken access control, missing checks, exposed keys and injection, ranked the findings and fixed them, most serious first.
- **Photos:** hidden location data is removed from every photo, which is resized on the phone and kept in private storage.
- **Reliable on free hosting:** the app wakes the sleeping API early, keeps asking while it starts and shows a clear message instead of an error.
- **Tested:** 165 automated API tests run against real endpoints with xUnit.

---

## More projects

### FootballSim: football competition management and simulation

**Next.js 16 · React · TypeScript · ASP.NET Core 10 · PostgreSQL**

A deployed platform for running competitions: creating tournaments, generating fixtures, simulating matches and calculating standings.

- Competition creation, team entry and fixture generation
- Match simulation and league tables
- Token-based authentication, email verification and HttpOnly sessions
- Admin dashboard and user management protected by roles
- PostgreSQL with Entity Framework Core on Supabase
- Responsive interface, branded loading states and an installable app

**Architecture:** Next.js on Vercel → ASP.NET Core API on Render → Supabase PostgreSQL. Champions League-style scheduling is still being refined.

[Live app](https://king-footballsimulator.vercel.app) · [Repositories](https://github.com/King-web-cell-05?tab=repositories)

---

### Summy Web: electronics storefront and admin dashboard

**Next.js 15 · React 19 · TypeScript (strict) · TanStack Query and Table · React Hook Form + Zod · Zustand · Recharts**

The customer shop and staff dashboard for Summy Solution & Technology Ventures, a Nigerian electronics and appliances retailer. I built the web app on top of an existing ASP.NET Core 10 API.

| Customer shop | Staff dashboard |
|---|---|
| Product pages, cart, checkout and account area | 22 pages for orders, payments, refunds, products, inventory, media and team |
| Guest cart in the browser, merged into the account at sign-in | Roles and permissions, store settings, email logs and audit logs |
| Flutterwave payments, always confirmed by the server before an order counts as paid | Sales, customer, product and payment analytics charts |
| Email verification and password reset | Dark mode, without changing the shop's look |

- **One API client:** it unwraps the API's standard answer format, shows field errors on the right inputs, and renews expired sign-ins with a single shared request even when many queries fail at once.
- **Tables that scale:** one shared table with paging, sorting and search done on the server, plus bulk actions and CSV export.
- **Admin edits reach the shop:** changes refresh both the browser's data and the pages the server already built, so prices, stock, photos and SEO tags stay current.
- **Honest about gaps:** where the API had no endpoint, such as a customer list, the dashboard uses real order data and says so on screen instead of inventing rows.
- **Checked:** strict type checks, a clean production build of all 39 routes, no lint errors and no known security issues in its packages.

**Status:** built and in final checks before launch, while the last data formats are confirmed with the API team.

---

### Employee Management System

**React · Vite · Tailwind CSS · React Router**

A dashboard for everyday HR work, with separate views for administrators and employees: employee records, attendance, leave requests, payroll and payslips, profiles and settings.

[Repository](https://github.com/King-web-cell-05/fullstack-ems)

---

### Client and product websites

| Project | What it is | Link |
|---|---|---|
| **House of 2Talk** | Grooming, events and entertainment brand with appointment booking and WhatsApp contact | [Live site](https://house-of-2talk-entertainment.vercel.app/) |
| **BrandLift Technologies** | Digital agency website with reusable components, animation and clear calls to action | [Live site](https://brandlift-technologies.vercel.app/) |
| **RealEstate** | Property browsing with listing and detail views | [Live site](https://realestate-alpha-eight.vercel.app/) |
| **Portfolio** | My selected work, skills, experience and contact details | [Live site](https://kingsleydada-portfolio.vercel.app/) |

### Other builds

- **YCT Connect+** (Next.js, ASP.NET Core, EF Core, SQL Server): a student platform with registration, sign-in and checks for school email addresses.
- **Chess** (C#, .NET, WPF): a desktop chess game exploring object-oriented design, board state and move rules.

---

## Toolbox

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)

**Frontend**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

**Backend and data**

![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-2367A8?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![xUnit](https://img.shields.io/badge/xUnit-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)

**Tools and hosting**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual_Studio-5C2D91?style=for-the-badge)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge)

---

## How I work

```mermaid
flowchart LR
  A["Understand<br/>the problem"] --> B["Design<br/>the experience"]
  B --> C["Model<br/>the data"]
  C --> D["Build and secure<br/>the API"]
  D --> E["Connect<br/>the interface"]
  E --> F["Test<br/>and deploy"]
  F --> G["Watch<br/>and improve"]
```

| Discipline | What I focus on |
|---|---|
| **Frontend** | Component structure, responsive design, accessibility, smooth interactions |
| **Backend** | REST APIs, authentication, authorization, business rules, validation |
| **Data and delivery** | Relational design, safe migrations, configuration, cloud hosting |
| **Quality** | Automated tests, security reviews, clear error messages, honest data |

**Currently going deeper into:** advanced ASP.NET Core patterns, large Next.js applications, PostgreSQL performance, API security, scheduling algorithms and production monitoring.

---

## GitHub activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=King-web-cell-05&show_icons=true&theme=github_dark&hide_border=true" alt="GitHub profile statistics" height="165" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=King-web-cell-05&layout=compact&theme=github_dark&hide_border=true" alt="Most used languages in public repositories" height="165" />

<img src="https://streak-stats.demolab.com?user=King-web-cell-05&theme=github-dark-blue&hide_border=true" alt="GitHub contribution streak" />

<sub>These cards come from outside services and may sometimes not load. They count public repositories only.</sub>

</div>

---

## Let's build something

I'm open to working on meaningful products: modern web apps, backend systems and tools for developers.

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-BAF56A?style=for-the-badge&logo=vercel&logoColor=111111)](https://kingsleydada-portfolio.vercel.app/)
[![Email](https://img.shields.io/badge/Email-Say_hello-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kingsleydada159@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dada-kingsley-a0858637a)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/King-web-cell-05)

**Dada Kingsley Oluwasanmi**

*Design thoughtfully. Engineer reliably. Keep improving.*

</div>
