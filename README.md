# ANGULAR — HR, Projects & Operations Portal

A large, dual-experience **Angular 16** frontend for an integrated HR, project-delivery and operations platform. Two role-focused applications share one codebase, service layer and component library:

- **Front Office** — employee self-service: job offers and candidacies, projects and tasks, invoices and contracts, leaves, attendance, training, events, quizzes and chat.
- **Back Office** — HR and operations console: recruitment pipeline, project and task management, finance, user administration, analytics, activity logs, monitoring views and platform configuration.

![Angular](https://img.shields.io/badge/Angular-16.2-DD0031?logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-4.9-3178C6?logo=typescript&logoColor=white)
![RxJS](https://img.shields.io/badge/RxJS-7.8-B7178C?logo=reactivex&logoColor=white)
![Angular Material](https://img.shields.io/badge/Angular%20Material-16-757575?logo=angular&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![Karma](https://img.shields.io/badge/tests-Karma%20%2B%20Jasmine-30D158)

> **Backend note:** this repository contains the Angular client only. It expects a REST API (and realtime/Jitsi services where enabled) that is maintained separately and is **not included** here.

---

## At a glance

| | |
| --- | --- |
| **Framework** | Angular `^16.2` (NgModule architecture, Angular CLI `16.2.14`) |
| **Routes** | 143 route definitions in `src/app/app-routing.module.ts` covering both experiences |
| **Services** | 42 files in `Services/` covering HTTP, auth, realtime, files, exports and domain logic |
| **Models** | 45 TypeScript models, DTOs, enums and status types |
| **Components** | 28 Back Office feature areas and 16 Front Office feature areas |
| **Tests** | 80 Karma/Jasmine spec files (`*.spec.ts`) |

## Feature tour

| Domain | Front Office (employee) | Back Office (HR / admin) |
| --- | --- | --- |
| **Recruitment** | Browse job offers, apply, manage a wishlist, follow candidacies, view/update interviews on a calendar and join Jitsi interview calls | Manage job offers, candidacies and interviews; view offer, candidacy and interview statistics |
| **Projects & delivery** | Browse/create/update projects, project details and calendar, saved projects, project tasks, Kanban board, project offers with map view, quotes | Projects and project charts, teams modal, project offers, action-log and data-flow lineage diagrams, inactive-entity review |
| **Tasks** | Tasks by project, Kanban board, task forms, filters and suggestions | Gantt chart (dhtmlx-gantt), Kanban board, to-do list, PM statistics and pie-chart views |
| **Finance** | Invoices and invoice items, contracts per project (create/edit/list), quotes (create/list/update) | Invoice-by-project view and employment-contract workflow screens |
| **People & time** | Leave requests, attendance, activity feed, training sessions, events | User administration (list, add, edit, detail), leave management and details, attendance lists, activities |
| **Learning & engagement** | Training sessions, events, quizzes (including quiz login flow) | Training sessions, rooms, events, quiz library and question management |
| **Collaboration** | Chat, interview video via Jitsi | Chat, room management |
| **Monitoring & analytics** | Activity and screenshot views | Dashboard, activity logs, data-flow lineage, screenshot display and face-recognition capture view |

## Architecture

```mermaid
flowchart LR
  subgraph SPA["Angular 16 SPA · AppModule + AppRoutingModule"]
    FO["Front Office<br/>employee self-service"]
    BO["Back Office<br/>HR & operations console"]
    CORE["Shared core<br/>Services · Models · Helpers · Interceptor"]
    FO --> CORE
    BO --> CORE
  end

  CORE -->|"REST / JSON · withCredentials"| API["Backend REST API<br/>separate project, not included"]
  CORE -->|"STOMP over WebSocket"| RT["Realtime / chat channel"]
  CORE -->|"Jitsi Meet"| VIDEO["Interview video calls"]
  CORE -->|"Leaflet + Nominatim proxy"| GEO["Maps & geocoding"]
```

- **One shared core.** Domain services in `src/app/Services` wrap HTTP calls, local storage, exports, geocoding, file uploads and chat; models in `src/app/Models` type the API payloads.
- **Two shells.** `AllTemplatBackComponent` and `AllTemplateFrontComponent` own the admin and employee layouts (sidebars, navbars, footers, theme customizer).
- **Credentialed requests.** `HttpRequestInterceptor` sets `withCredentials: true` on every outgoing request; auth, token and local-storage helpers live in `Services/` and `Helpers/`.
- **Rich client tooling.** Charts, Gantt/Kanban boards, calendars, maps, WYSIWYG editing, PDF/Excel export and video calls are all integrated on the client.

## Tech stack

| Area | Libraries |
| --- | --- |
| **Core** | Angular `^16.2` (common, router, forms, animations, CDK, Material), TypeScript `~4.9.5`, RxJS `~7.8`, Zone.js `~0.14` |
| **UI** | Angular Material `16.2.14`, Bootstrap `5.3.3`, ng-bootstrap `15`, ngx-bootstrap `12`, ngx-toastr, angular-feather, ngx-avatars |
| **Charts** | `@swimlane/ngx-charts` 20.5, `d3` 7.9, `highcharts` 11 + `angular-highcharts` 16 |
| **Planning** | FullCalendar 6, angular-calendar, `dhtmlx-gantt` 8 |
| **Maps & content** | Leaflet 1.9, leaflet-geosearch, leaflet-searchbox, CKEditor 5 Angular, emoji-mart |
| **Realtime** | `@stomp/stompjs` 7, sockjs-client, stompjs, ngx-stomp, ngx-socket-io |
| **Documents & exports** | ExcelJS, SheetJS (`xlsx`), jsPDF, html2canvas, html2pdf.js, pdfmake, file-saver |
| **Security & forms** | ng-recaptcha, ngx-captcha, ngx-cookie-service, ngx-mat-multi-sort, date-fns |
| **Testing** | Karma 6.4, Jasmine 4.6, karma-coverage, karma-jasmine-html-reporter |

## Getting started

### Prerequisites

- **Node.js 18 LTS** (Angular 16 supports Node `^16.14.0 || ^18.10.0`) and npm
- A running backend API matching the endpoints expected by the services (optional for UI-only exploration of static screens)
- Google Chrome for `npm test`

### Install and run

```bash
npm install
npm start          # ng serve → http://localhost:4200
```

The dev server uses `proxy.conf.json`, which proxies `/api/*` to OpenStreetMap Nominatim for Leaflet geosearch.

### Build

```bash
npm run build      # production build → dist/angular
```

### Test

```bash
npm test           # Karma + Jasmine in watch mode (Chrome)
```

### Connect the backend

There is no `src/environments/` folder yet: API base URLs are configured inside the services under `src/app/Services/`. Point them at your running backend (or add Angular environment files) before using authenticated or data-driven screens.

## Project structure

```text
.
├── angular.json                 # build / serve / test targets, global styles & assets
├── proxy.conf.json              # dev proxy for /api → Nominatim geocoding
├── package.json                 # Angular 16 dependencies & scripts
└── src/
    ├── app/
    │   ├── app.module.ts        # single NgModule with all feature declarations
    │   ├── app-routing.module.ts# 143 route definitions for both experiences
    │   ├── BackOffice/
    │   │   ├── all-templat-back/ navbar-back/ sidebar-back/ footer-back/
    │   │   └── Pages/           # dashboard, JobOffer, Project, Task, Quiz, chat, …
    │   ├── FrontOffice/
    │   │   ├── all-template-front/ header-front/ footer-front/ home-front/
    │   │   └── pages/           # JobOffer, Project, Task, Invoice, contract, …
    │   ├── Services/            # 42 service-layer files (HTTP, auth, realtime, domain)
    │   ├── Models/              # 45 interfaces, DTOs, enums and status types
    │   ├── Helpers/             # HTTP interceptor
    │   ├── customizer/          # theme customizer
    │   ├── feedback-stats-chart-d3/
    │   └── jitsi-meet/          # Jitsi video component
    ├── assets/                  # images, styles, fonts and theme assets
    ├── index.html
    ├── main.ts
    └── styles.css
```

## Design notes & limitations

- **Frontend only.** Screens depend on a separate REST/realtime backend. Without it, data-driven views will be empty or fail until endpoints are configured.
- **NgModule-first codebase.** Built before Angular standalone components became the default; features are declared in `AppModule` and routed through one routing module.
- **Demo-grade configuration.** API URLs live in services and there are no environment files. Before deploying, centralize configuration, review auth/cookie settings and audit access to admin-only screens.
- **Spec coverage is partial.** 80 spec files exist and Karma/Jasmine is configured, but they were generated alongside components and should be extended before relying on them as a regression suite.

---

Built with Angular 16 · maintained by [Thamer Souelmi](https://github.com/thamer-souelmi)
