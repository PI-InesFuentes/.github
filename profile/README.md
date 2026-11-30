<p align="center">
  <a href="https://github.com/PI-InesFuentes/Nudo"><img src="./nudo-banner-v2.svg" alt="Nudo: workshop bookings tied to their materials" width="100%"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-phase_5_of_8_·_interface_%26_client-A21313?style=flat-square" alt="Status: phase 5 of 8, interface and client">
  <img src="https://img.shields.io/badge/React-6B0F14?style=flat-square&logo=react&logoColor=F5F5F5" alt="React">
  <img src="https://img.shields.io/badge/Vite-6B0F14?style=flat-square&logo=vite&logoColor=F5F5F5" alt="Vite">
  <img src="https://img.shields.io/badge/Node.js-6B0F14?style=flat-square&logo=nodedotjs&logoColor=F5F5F5" alt="Node.js">
  <img src="https://img.shields.io/badge/PostgreSQL-6B0F14?style=flat-square&logo=postgresql&logoColor=F5F5F5" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Cloud_Run-6B0F14?style=flat-square&logo=googlecloud&logoColor=F5F5F5" alt="Google Cloud Run">
  <img src="https://img.shields.io/badge/Supabase-6B0F14?style=flat-square&logo=supabase&logoColor=F5F5F5" alt="Supabase">
  <img src="https://img.shields.io/badge/Figma-6B0F14?style=flat-square&logo=figma&logoColor=F5F5F5" alt="Figma">
</p>

### 🧵 What is Nudo?

**Nudo** (Spanish for *knot*) is my Intermodular Project for the Web Application Development program (DAW): a web app for **small craft workshops**, such as ceramics studios, painting academies, candle makers or knitting shops.

In these businesses, seats and materials are tracked separately and by hand, through Instagram DMs, WhatsApp, notebooks and spreadsheets. That leads to double bookings, wasted or missing material, and cancellations that never free anything up. Nudo ties both together:

- **Booking a seat reserves its material**, and cancelling returns it to stock.
- **No seat or no material means no booking**, even when two people try to take the last one at the same time.
- **Students pick their materials when they book** (glaze colour, candle scent...) and see any extra cost before confirming.
- **Instructors know in advance** who is coming and what each person chose.
- **Owners get one shared stock** across all workshops, with low-stock alerts and a full history.

It is planned as a **B2B SaaS**: each studio signs up as its own business, with its data kept separate from the others, and three profiles (student, instructor and owner) with different permissions.

### 🎨 Visual identity

**Greys with a red thread.** A calm grey base lets each studio's own work stand out, and a single red, *Rojo Nudo*, runs through the interface like a thread. The logotype is drawn as one continuous line that loops into a knot, the knot that gives the project its name.

- **Typography:** **MuseoModerno**, a rounded geometric typeface, for titles, text and interface. **Tropical Morline Alt** is kept for one or two accent words, never whole headlines.
- **Graphic resources taken from the crafts themselves:** a loose 2 px thread that crosses the layout and ties a loop, cross-stitch for icons and borders, sewn labels and lace over images.
- **Interface:** buttons, labels, alerts, forms and workshop cards with their states, designed before writing any code.

🎨 **[Open the Figma file](https://www.figma.com/design/Y8cxcn9bG3HfjOTWYRuN4T/Nudo---TFC?node-id=80-1729)**: research and ideation, brand guide, style guide, low and high fidelity wireframes and the booking prototype.

### 🛠️ How it will be built

| Layer | Choice | Why |
|---|---|---|
| Frontend | React · Vite · React Router | The booking screen updates live as materials are picked |
| Backend | Node.js | JavaScript on both client and server: less to learn and maintain as a one-person team. The framework and libraries are chosen in task T03 after a small transaction test, with Express as the fallback |
| Database | PostgreSQL | Strongly related data that needs integrity and transactions with row locking |
| API | REST · JSON over HTTPS | Clear separation between client and server |
| Deploy | Google Cloud Run + Supabase (EU) | Free tiers that cover the demo with three sample studios |
| Testing env | Ubuntu Server + Tailscale | Private HTTPS access from my own devices, including my phone |
| Workflow | GitHub Issues + Projects · Conventional Commits | Every task is an issue with its phase, dates and hours |

> [!NOTE]
> The server moved from Laravel to Node.js during Phase 3 (change CAM-01 in the [change log](https://github.com/PI-InesFuentes/Nudo/blob/main/docs/seguimiento/cambios.md)).

### 🗺️ Roadmap

The code, the schedule and the tracking documents live in **[Nudo](https://github.com/PI-InesFuentes/Nudo)**. The plan has 47 tasks and 154 hours, tracked on the [project board](https://github.com/orgs/PI-InesFuentes/projects/1).

| Phase | Dates | Status |
|---|---|---|
| 1 · [Need analysis & proposal](https://github.com/PI-InesFuentes/2do-Fase1-Necesidad-y-propuesta-proyecto) | | ✅ Done |
| 2 · [Design & feasibility](https://github.com/PI-InesFuentes/2do-Fase2-Diseno-y-viabilidad-proyecto) | | ✅ Done |
| 3 · [Execution planning](https://github.com/PI-InesFuentes/2do-Fase3-Planificacion-de-la-ejecucion) | Delivered 15/11/2026 | ✅ Done |
| 4 · Initial tracking & prototyping | Delivered 29/11/2026 | ✅ Done: repository and board, sketches, visual identity, booking prototype and tracking plan |
| 5 · Interface & client | 30/11 – 26/12/2026 | 🚧 In progress: data model, API design and every screen in React |
| 6 · Server & integration | 28/12/2026 – 23/01/2027 | ⬜ Auth, workshops, stock, bookings and tests |
| 7 · Deployment, testing & reports | 25/01 – 06/02/2027 | ⬜ Cloud Run release, requirement checks, user tests and manuals |
| 8 · Tracking close-out & defence | 08/02 – 11/02/2027 | ⬜ Final report and presentation |

<details>
<summary><b>📚 First year (2025/2026): where it started</b></summary>
<br>

In first year I built a generic **resource booking system** across several course modules, all collected in **[1ro-Entregas-Centralizadas-primero](https://github.com/PI-InesFuentes/1ro-Entregas-Centralizadas-primero)**.

| Layer | Deliverable | Stack |
|---|---|---|
| 🗄️ Data | [E/R model](https://github.com/PI-InesFuentes/1ro-Entrega1-BRD-Modelo-E-R) → [Relational model](https://github.com/PI-InesFuentes/1ro-Entrega3-BD-Diseno-logico-El-modelo-relacional) → [Physical SQL](https://github.com/PI-InesFuentes/1ro-Entrega5-BD-Diseno-fisico-El-modelo-fisico-en-SQL) | MariaDB / MySQL |
| 🔌 API | [REST API design](https://github.com/PI-InesFuentes/1ro-Entrega7-Diseno-de-API-REST-para-tu-sistema-de-reservas) | OpenAPI 3.0 · Swagger UI |
| ☕ Backend | [Booking CRUD](https://github.com/PI-InesFuentes/1ro-Entrega9-PROGRAMACION-CRUD-Reservas) | Java 21 · JDBC · MVC + DAO |
| 🎨 Frontend | [Consultancy website](https://github.com/PI-InesFuentes/1ro-Entrega6-LMSGI-Web-Consultora-HTML-CSS) | HTML5 · CSS3 |
| 🛠️ Ops | [XAMPP setup](https://github.com/PI-InesFuentes/1ro-Entrega2-SI-Instalacion-Entorno-de-trabajo-con-XAMPP) · [NAS backups](https://github.com/PI-InesFuentes/1ro-Entrega8-COPIA-DE-SEGURIDAD-COLABORATIVA-EN-NAS) · [Git & GitHub](https://github.com/PI-InesFuentes/1ro-Entrega4-EDE-Repositorio-de-GitHub) | XAMPP · NAS · Git |

</details>

### 👩‍💻 Author

**Inés Fuentes Martínez**, Full-Stack Developer
[GitHub](https://github.com/lylyam) · [LinkedIn](https://www.linkedin.com/in/ines-fuentes-martinez/)
