# ApexGuild Workflow

> Enterprise Multi-Tier Approval & Finite State Machine Platform

![PHP 8.3 MVC](https://img.shields.io/badge/PHP_8.3_MVC-1e293b?style=flat-square) ![SQLite PDO](https://img.shields.io/badge/SQLite_PDO-1e293b?style=flat-square) ![RBAC & FSM](https://img.shields.io/badge/RBAC_%26_FSM-1e293b?style=flat-square) ![Vanilla ES6 JS](https://img.shields.io/badge/Vanilla_ES6_JS-1e293b?style=flat-square) ![License-MIT](https://img.shields.io/badge/License--MIT-blue?style=flat-square)

![ApexGuild Workflow Official Banner](docs/banner.svg)

## 📌 Executive Overview

Modular PHP 8.3 object-oriented MVC business process management system enforcing deterministic multi-tier approvals across Requester, Manager, CFO, and Admin roles with SQLite PDO audit logging.

### Key Features
- Deterministic Finite State Machine (`Draft` -> `In_Review` -> `Manager Approved` -> `CFO Approved` -> `Fulfilled`)
- Granular Role-Based Access Control (RBAC) with approval limits and audit trail
- Dynamic JSON schema form compiler with server-side validation
- 1-click demo role switcher and 20/20 PHP integration test suite (`tests/SystemTest.php`)

---

## 🏛️ System Architecture

![ApexGuild Workflow Architecture Diagram](docs/diagram.svg)

---

## 📷 Live Application Interface

Below is a genuine live capture rendered from the running local application:

![ApexGuild Workflow Live Interface](docs/preview.png)

---

## 🛠️ Tech Stack

- **PHP 8.3 MVC**
- **SQLite PDO**
- **RBAC & FSM**
- **Vanilla ES6 JS**

---

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/pushpikaodisha/apexguild-workflow.git
   cd apexguild-workflow
   ```

2. Start the PHP development server from `public/`:
   ```bash
   php -S localhost:8000 -t public
   ```
   Open `http://localhost:8000/` and run integration checks with `php tests/SystemTest.php`.

---

## 👨‍💻 Author & Lead Maintainer

<table>
  <tr>
    <td align="center" width="150" valign="middle">
      <a href="https://github.com/pushpikaodisha">
        <img src="https://github.com/pushpikaodisha.png" width="105" height="105" style="border-radius: 50%;" alt="Pushpika Odisha" />
      </a>
      <br /><br />
      <b>Pushpika Odisha</b><br />
      <sub><i>Full-Stack Engineer</i></sub>
    </td>
    <td valign="top">
      <p>
        Designed, engineered, and maintained by <b>Pushpika Odisha</b>. Full-Stack Engineer focused on building scalable web architectures, robust backend systems, and responsive, high-performance digital experiences.
      </p>
      <p>
        <a href="https://github.com/pushpikaodisha"><img src="https://img.shields.io/badge/GitHub-pushpikaodisha-181717?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub Profile" /></a>
        <a href="mailto:pushpikaodisha.contact@gmail.com"><img src="https://img.shields.io/badge/Email-pushpikaodisha.contact%40gmail.com-EA4335?style=flat-square&amp;logo=gmail&amp;logoColor=white" alt="Contact Email" /></a>
        <a href="https://github.com/pushpikaodisha?tab=repositories"><img src="https://img.shields.io/badge/Portfolio-Featured_Repositories-2563EB?style=flat-square&amp;logo=codeforces&amp;logoColor=white" alt="Portfolio" /></a>
      </p>
    </td>
  </tr>
</table>

---

## 📄 License

Distributed under the **MIT License**.
