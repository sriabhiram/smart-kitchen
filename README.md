# smart-kitchen
Here is the initial `README.md` for **SmartLunch AI**. It covers the project vision, architecture, technology stack, setup instructions, API endpoints, development roadmap and security considerations.

# SmartLunch AI

**AI-Powered School Lunch Subscription and Kitchen Operations Platform**

SmartLunch AI is a web-based platform designed to simplify school lunch subscriptions, parent communication, payment processing and kitchen operations.

Parents can register their children, view weekly menus, subscribe to lunch plans, make payments and interact with an AI-powered chatbot. Kitchen administrators can manage subscriptions, monitor daily meal requirements and receive automated preparation summaries.

The application will initially support fewer than 50 students, with an architecture designed to scale as the business grows.

---

## 1. Project Objectives

The platform aims to:

1. Register parents and their children.
2. Maintain school information and delivery eligibility.
3. Capture weekly lunch subscriptions.
4. Store food preferences and allergy information.
5. Validate whether a school is within the delivery area.
6. Process subscription payments.
7. Send reminders before the next subscription period.
8. Provide an AI-powered conversational subscription assistant.
9. Generate daily kitchen preparation summaries.
10. Provide an administrator portal for managing operations.

## 2. Key Features

### Parent Portal

- Parent registration and login.
- Register and manage multiple children.
- Add school and food preference details.
- View weekly lunch menus.
- Subscribe, renew, pause or cancel subscriptions.
- Make online payments.
- View subscription and payment history.
- Receive subscription reminders and notifications.

### AI Chatbot

Parents can interact using natural language.

Example:

> Please subscribe lunch for my son Arjun next week. He studies at ABC School and prefers vegetarian food.

The AI assistant will:

- Understand the parent's request.
- Extract relevant subscription details.
- Ask questions when information is missing.
- Validate school delivery eligibility through backend services.
- Retrieve menu and pricing information.
- Request confirmation before creating a subscription.
- Initiate payment through the payment gateway.

### Kitchen Operations

- View daily subscription counts.
- Generate total lunch preparation quantities.
- View school-wise delivery requirements.
- Identify food preference categories.
- Highlight allergy information for kitchen staff.
- Generate daily preparation reports.

### Administrator Portal

- Manage parents, students and schools.
- Configure weekly menus and food plans.
- Configure delivery areas.
- Monitor subscriptions and payments.
- View daily kitchen summaries.
- Manage notifications and reminders.

## 3. Technology Stack

| Component            | Technology                |
| -------------------- | ------------------------- |
| Frontend             | React                     |
| Programming language | TypeScript                |
| Build tool           | Vite                      |
| UI framework         | Material UI               |
| Mobile application   | Progressive Web App (PWA) |
| Backend              | Python                    |
| API framework        | FastAPI                   |
| Data validation      | Pydantic                  |
| ORM                  | SQLAlchemy 2.x            |
| Database             | PostgreSQL                |
| Database hosting     | Supabase                  |
| Database migrations  | Alembic                   |
| AI integration       | OpenAI API                |
| AI orchestration     | LangGraph                 |
| AI tool integration  | MCP                       |
| Payment gateway      | Razorpay                  |
| Notifications        | Web Push API              |
| Scheduling           | APScheduler               |
| Backend testing      | Pytest                    |
| Frontend testing     | Playwright                |
| Containerisation     | Docker                    |
| CI/CD                | GitHub Actions            |
| Frontend hosting     | Vercel                    |
| Backend hosting      | Render or equivalent      |

## 4. Architecture

The application follows a **modular monolithic architecture**.

```
                  PARENTS / ADMIN
                         |
             +-----------+-----------+
             |                       |
        AI CHATBOT             SUBSCRIPTION FORMS
             |                       |
             +-----------+-----------+
                         |
                  REACT PWA
                         |
                    FASTAPI
                         |
          +--------------+--------------+
          |              |              |
      BUSINESS         AI AGENT       SCHEDULER
       SERVICES       LangGraph       APScheduler
          |              |              |
          +--------------+--------------+
                         |
                   SQLAlchemy
                         |
                   PostgreSQL
                     Supabase
                         |
          +--------------+--------------+
          |              |              |
       Razorpay        Maps          Web Push
       Payments      Integration    Notifications
```

### Architecture Principles

- Start with a modular monolith rather than microservices.
- Keep business logic separate from API endpoints.
- Use PostgreSQL as the permanent source of truth.
- Keep AI agents separate from critical business operations.
- Require explicit parent confirmation before subscription creation.
- Verify payments using authenticated payment gateway webhooks.
- Use human approval for ambiguous or sensitive operations.

## 5. Repository Structure

```
smartlunch-ai/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   └── routes/
│   │   │       ├── parents.py
│   │   │       ├── schools.py
│   │   │       └── students.py
│   │   │
│   │   ├── core/
│   │   │   └── config.py
│   │   │
│   │   ├── db/
│   │   │   ├── base.py
│   │   │   └── session.py
│   │   │
│   │   ├── models/
│   │   │   ├── parent.py
│   │   │   ├── school.py
│   │   │   └── student.py
│   │   │
│   │   ├── schemas/
│   │   │   ├── parent.py
│   │   │   ├── school.py
│   │   │   └── student.py
│   │   │
│   │   └── main.py
│   │
│   ├── migrations/
│   ├── tests/
│   ├── .env.example
│   ├── .gitignore
│   ├── alembic.ini
│   └── requirements.txt
│
├── frontend/
│
├── docs/
│   ├── architecture.md
│   ├── database-design.md
│   ├── api-design.md
│   └── deployment.md
│
├── .github/
│   └── workflows/
│
├── docker-compose.yml
└── README.md
```

Additional modules will be introduced as development progresses.

## 6. Database Design

Initial entities:

| Entity            | Purpose                                |
| ----------------- | -------------------------------------- |
| Parents           | Parent account and contact details     |
| Students          | Children registered by parents         |
| Schools           | School information and location        |
| Food Plans        | Available lunch plans                  |
| Menus             | Weekly menu details                    |
| Subscriptions     | Weekly subscription records            |
| Subscription Days | Individual delivery dates              |
| Payments          | Payment transactions                   |
| Delivery Zones    | School delivery eligibility            |
| Delivery Records  | Daily delivery tracking                |
| Notifications     | Parent and administrator notifications |
| Audit Logs        | Important business activity history    |

A parent can register multiple students. Each student belongs to a school and can have multiple subscription records over time.

## 7. Local Development Setup

### Prerequisites

Install:

- Python 3.12 or later
- Node.js LTS
- Git
- Visual Studio Code or PyCharm
- Supabase account

### Clone the repository

```
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd smartlunch-ai
```

### Backend Setup

Navigate to the backend:

```
cd backend
```

Create a virtual environment:

```
python -m venv .venv
```

Activate it.

**Windows:**

```
.venv\Scripts\activate
```

**macOS/Linux:**

```
source .venv/bin/activate
```

Install dependencies:

```
pip install -r requirements.txt
```

### Environment Configuration

Create a `.env` file inside the backend directory.

```
DATABASE_URL=postgresql+psycopg://USERNAME:PASSWORD@HOST:5432/postgres
```

Replace the placeholders with the database connection details from Supabase.

Never commit `.env` or production credentials to GitHub.

### Run Database Migrations

```
alembic upgrade head
```

### Start the Backend

```
uvicorn app.main:app --reload
```

Backend URL:

```
http://localhost:8000
```

Swagger API documentation:

```
http://localhost:8000/docs
```

Health check:

```
http://localhost:8000/health
```

## 8. Initial API Endpoints

| Method | Endpoint                   | Description        |
| ------ | -------------------------- | ------------------ |
| GET    | `/health`                  | Application health |
| POST   | `/api/parents`             | Register parent    |
| GET    | `/api/parents/{parent_id}` | Retrieve parent    |
| POST   | `/api/schools`             | Register school    |
| GET    | `/api/schools`             | List schools       |
| POST   | `/api/students`            | Register student   |
| GET    | `/api/students`            | List students      |

More APIs will be added for authentication, menus, subscriptions, payments, notifications and kitchen operations.

## 9. AI Integration Strategy

The AI component will use an LLM orchestrated through LangGraph.

### AI Responsibilities

- Understand natural language requests.
- Extract subscription details.
- Identify missing information.
- Ask contextual follow-up questions.
- Call approved backend tools.
- Explain menus and subscription options.
- Assist parents with common questions.

### Backend Responsibilities

The backend remains responsible for:

- Data validation.
- School delivery eligibility.
- Subscription pricing.
- Subscription creation.
- Payment verification.
- Allergy-related operational safeguards.
- Daily kitchen counts.

The AI agent must not directly modify database records or independently confirm payments.

### Planned AI Technologies

- Large Language Models (LLMs)
- Prompt engineering
- Structured outputs
- Function/tool calling
- LangGraph
- Model Context Protocol (MCP)
- AI security and guardrails
- Human-in-the-loop workflows

## 10. Development Roadmap

| Phase   | Deliverables                                                  |
| ------- | ------------------------------------------------------------- |
| Phase 1 | Python backend, FastAPI, PostgreSQL, SQLAlchemy and Alembic   |
| Phase 2 | React frontend, authentication and parent/admin portals       |
| Phase 3 | Weekly menus, subscriptions, delivery validation and Razorpay |
| Phase 4 | PWA installation and notifications                            |
| Phase 5 | LLM integration and conversational AI chatbot                 |
| Phase 6 | LangGraph workflows, MCP and human approval                   |
| Phase 7 | Automated reminders and kitchen reporting                     |
| Phase 8 | Automated testing, Docker, CI/CD and cloud deployment         |

## 11. Testing Strategy

### Backend

Use Pytest and HTTPX for:

- API testing.
- Database operations.
- Request validation.
- Subscription business rules.
- Payment webhook verification.
- Delivery eligibility.
- Authentication and authorisation.

### Frontend

Use Playwright for:

- Parent registration.
- Student registration.
- Subscription workflow.
- Payment workflow.
- Responsive UI testing.
- PWA functionality.

### AI Testing

Test:

- Natural language extraction accuracy.
- Missing information handling.
- Tool selection.
- Invalid or ambiguous requests.
- Prompt injection resistance.
- Human escalation.
- Confirmation before sensitive actions.

## 12. Security and Production Readiness

Before commercial deployment, implement:

- Secure authentication and role-based access control.
- Parent ownership checks for student records.
- HTTPS and secure secret management.
- Payment gateway signature verification.
- Idempotent payment webhook processing.
- Audit logging.
- Database backups.
- Data retention and deletion policies.
- Parental consent and appropriate protection of children's information.
- Explicit allergy confirmation and kitchen acknowledgement.
- Applicable Indian DPDP compliance requirements.
- Applicable FSSAI licensing and food-safety requirements.

The initial development version is not intended for handling real customer or payment data until these safeguards are implemented and tested.

## 13. Project Status

**Current stage:** Phase 1 – Backend foundation.

| Module                 | Status                 |
| ---------------------- | ---------------------- |
| Project architecture   | Defined                |
| Technology stack       | Selected               |
| Project structure      | Defined                |
| FastAPI application    | Initial implementation |
| PostgreSQL integration | In progress            |
| Parent APIs            | Initial implementation |
| School APIs            | Initial implementation |
| Student APIs           | Initial implementation |
| Database migrations    | In progress            |
| React frontend         | Planned                |
| AI chatbot             | Planned                |
| Payment integration    | Planned                |
| PWA                    | Planned                |
| CI/CD                  | Planned                |

## 14. Learning Objectives

SmartLunch AI is also an end-to-end engineering learning project.

The implementation is intended to provide practical experience in:

- Python backend development.
- Modern REST API architecture.
- PostgreSQL database design.
- React and TypeScript application development.
- Cloud deployment.
- Generative AI and LLM integration.
- AI agents and LangGraph.
- MCP-based tool integration.
- AI security and guardrails.
- Payment gateway integration.
- CI/CD and automated testing.
- End-to-end system design.

---

**SmartLunch AI – Making school lunch subscriptions smarter, simpler and more efficient.**

**Next step:** Save this as `README.md` in the root of your `smartlunch-ai` repository. As we implement each phase, we can update the project status and documentation to reflect the actual working application.
