# LU-CareerConnect

A placement management web application that allows a college placement cell to post job descriptions from recruiting companies, and enables students to browse and access those opportunities in one place.

## 🚀 Features

### Student Features

* View all posted job descriptions (JDs) from companies
* Filter/search jobs by company, role, or eligibility criteria
* View detailed job requirements and application deadlines
* Student registration and login
* Profile management (academic/personal details)

### Placement Cell (Admin) Features

* Post, edit, and delete job descriptions
* Manage company and recruiter details
* Set eligibility criteria per job posting
* Track student applications/interest per job
* Dashboard overview of active job postings

## 🛠️ Tech Stack

* **Backend:** Python, FastAPI
* **Database:** MySQL
* **API Style:** RESTful APIs built with FastAPI
* **Tools:** Git, Uvicorn (ASGI server)

## 💻 Technical Implementation

**Architecture:** FastAPI backend serving RESTful APIs, backed by a MySQL relational database

**Key Components Built:**

* REST API endpoints for job postings, companies, and student data
* MySQL database schema with relationships between students, companies, and job postings
* Request validation using Pydantic models
* Role-based access for students vs. placement cell/admin
* CRUD operations for managing job descriptions

**Code Quality:**

* Type-safe request/response handling via Pydantic
* Clean separation of routes, models, and database logic
* Input validation and error handling on all endpoints
* Structured, maintainable FastAPI project layout

---

Full source code available for review upon request.
