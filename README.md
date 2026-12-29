# Django Task Manager

Task management web app built with Django supporting user accounts, task assignment, and photo attachments per task.

## Project Structure

```text
task-manager/
├── accounts/          # Custom User model & auth
├── tasks/             # Task and TaskPhoto models, views, URLs
├── task_manager/      # Project settings and routing
├── static/
├── templates/
├── initial_data.json  # Sample seed fixture
├── manage.py
└── requirements.txt
```

## Database Design

```mermaid
erDiagram
    User ||--o{ Task : "assigned_to"
    Task ||--o{ TaskPhoto : "attaches"

    User {
        int id PK
        string username
        string email
    }
    Task {
        int id PK
        int assigned_user_id FK
    }
    TaskPhoto {
        int id PK
        int task_id FK
    }
```

## Running Locally

```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py loaddata initial_data.json
python manage.py runserver
```

---

Built by **Md Shamsuzzaman (Rafi)** | [asyncrafi.github.io](https://asyncrafi.github.io/) | [LinkedIn](https://www.linkedin.com/in/asyncrafi)
