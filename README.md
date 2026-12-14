# SupportIQ — AI-Powered Customer Support Ticket Triage System

## Private AI Engineering Project

An AI-powered customer support ticket classification and triage system that automatically analyzes incoming support messages, predicts ticket categories, determines priority levels, and recommends the appropriate support team.

The system combines:

- Machine Learning classification developed using Python and Scikit-learn
- TF-IDF text feature extraction
- Logistic Regression classification model
- FastAPI backend for ticket processing and management
- SQLite database for ticket and review persistence
- Streamlit interactive operations dashboard
- Human-in-the-loop review workflow

---

# 📌 Project Overview

Customer support teams receive large volumes of messages related to different issues, including account problems, billing inquiries, delivery issues, and technical difficulties.

Manually reviewing and assigning every ticket can increase response times and operational workload.

SupportIQ addresses this problem by automatically analyzing incoming support messages and generating structured triage decisions.

The system performs:

- Automatic ticket category classification
- AI confidence score generation
- Priority determination
- Support team routing
- Low-confidence prediction detection
- Sensitive ticket identification
- Human review flagging
- Ticket history and review tracking

---

# 🎯 Project Objectives

The main objectives of this system are:

- Automate customer support ticket classification
- Reduce manual ticket categorization
- Identify high-priority support requests
- Improve ticket routing efficiency
- Detect uncertain AI predictions
- Support human-in-the-loop decision-making
- Maintain ticket processing and review history
- Provide an interactive enterprise-style monitoring dashboard

---

# 🧠 Machine Learning Model

## Algorithm Used

### TF-IDF + Logistic Regression

The system uses a text classification pipeline combining TF-IDF vectorization and Logistic Regression.

**TF-IDF (Term Frequency–Inverse Document Frequency)**

TF-IDF converts customer support messages into numerical feature representations.

It helps identify important words and expressions within support messages.

**Logistic Regression**

The Logistic Regression classifier predicts the most likely support ticket category using the extracted text features.

The model was selected because:

- Suitable for text classification
- Efficient for relatively small datasets
- Provides class probability estimates
- Supports interpretable baseline experimentation
- Integrates effectively with Scikit-learn pipelines

---

# 🔍 Ticket Classification

The model identifies four primary support categories.

| Category | Description |
|---|---|
| Account | Login, registration and account-related issues |
| Billing | Payments, invoices and subscription issues |
| Delivery | Shipping, delivery and order-related problems |
| Technical | Software errors and technical difficulties |

---

# 🎯 AI-Powered Decision Engine

After classification, SupportIQ processes the prediction through a decision engine.

The decision engine considers:

- Predicted category
- Model confidence
- Ticket priority
- Sensitive content indicators
- Human review requirements

### Human Review Mechanism

The system flags tickets for human review when:

- AI prediction confidence is below the configured threshold
- A ticket contains potentially sensitive content
- The automated decision requires additional verification

This approach combines automated AI classification with human supervision.

---

# 🏗 System Architecture

```text
                 Customer
                     |
                     ↓
             Support Ticket
                     |
                     ↓
              FastAPI Backend
                     |
                     ↓
           Input Validation
                     |
                     ↓
           Text Preprocessing
                     |
                     ↓
             TF-IDF Vectorizer
                     |
                     ↓
          Logistic Regression Model
                     |
                     ↓
           Classification Result
                     |
                     ↓
             Decision Engine
                     |
          ┌──────────┴──────────┐
          ↓                     ↓
    Automated Routing     Human Review
          |                     |
          └──────────┬──────────┘
                     |
                     ↓
               SQLite Database
                     |
                     ↓
           Streamlit Dashboard
                     |
                     ↓
          Support Operations Team
```

---

# 🖥 Backend Application (FastAPI)

## FastAPI

The backend provides REST API endpoints for ticket processing, classification, management and review operations.

### Main API Functionalities

- Health monitoring
- Create new support tickets
- Retrieve ticket records
- List and filter tickets
- Generate AI classification results
- Retrieve ticket details
- Manage human review workflows
- Retrieve review history

### API Documentation

FastAPI automatically generates interactive API documentation through Swagger UI.

```text
http://localhost:8000/docs
```

---

# 🗄 Database Management

## SQLite

SQLite is used to persist support ticket information and AI processing results.

The database maintains:

- Customer support tickets
- Classification predictions
- Decision results
- Human review records
- Review history

The persistence layer allows ticket information and review activities to remain available across application restarts.

---

# 📊 Streamlit Operations Dashboard

## Streamlit

The Streamlit dashboard provides an interactive interface for support operations teams.

Users can:

- Monitor incoming support tickets
- View AI classification results
- Search and filter tickets
- Monitor AI confidence scores
- Identify tickets requiring human review
- Inspect ticket details
- Review ticket processing history
- Submit new support tickets

---

# ✨ Dashboard Features

## Overview Dashboard

Provides a high-level view of support operations.

Includes:

- Total support tickets
- Ticket category distribution
- Priority distribution
- AI classification insights
- Human review queue overview

---

## Ticket Management

Allows support teams to manage incoming customer support requests.

Features:

- Ticket listing
- Search functionality
- Category filtering
- Priority filtering
- Ticket detail inspection
- AI prediction visibility

---

## AI Insights

Provides information about the machine learning classification process.

Includes:

- Predicted ticket category
- AI confidence score
- Classification information
- Category distribution
- Prediction insights

---

## Human Review Queue

Displays tickets that require additional human attention.

Features:

- Low-confidence prediction identification
- Sensitive ticket review
- Review status tracking
- Human decision recording

---

## Review History

Maintains a history of human review activities.

Allows support teams to inspect previously reviewed tickets and their recorded decisions.

---

# 📸 User Interface Screenshots

## Dashboard Overview

Add your Streamlit dashboard screenshot here:

```text
screenshots/dashboard_overview.png
```

![SupportIQ Dashboard Overview](screenshots/dashboard_overview.png)

---

## Ticket Management

Add your ticket management screenshot here:

```text
screenshots/ticket_management.png
```

![SupportIQ Ticket Management](screenshots/ticket_management.png)

---

## Human Review Queue

Add your human review screenshot here:

```text
screenshots/human_review.png
```

![SupportIQ Human Review](screenshots/human_review.png)

---

## AI Classification Result

Add your AI classification screenshot here:

```text
screenshots/ai_classification.png
```

![SupportIQ AI Classification](screenshots/ai_classification.png)

---

# 🛠 Technology Stack

## Programming

- Python

## Machine Learning

- Scikit-learn
- TF-IDF Vectorizer
- Logistic Regression

## Data Processing

- Pandas
- NumPy

## Backend Development

- FastAPI
- Pydantic
- Uvicorn

## Database

- SQLite

## Frontend

- Streamlit

## Testing

- Pytest
- HTTPX

## Development Tools

- Visual Studio Code
- Git
- GitHub

---

# 📂 Project Structure

```text
SupportIQ-AI-Ticket-Triage/
│
├── app/
│
├── api/
│
├── models/
│
├── data/
│   ├── raw/
│   │
│   └── processed/
│
├── tests/
│
├── dashboard/
│
├── database/
│
├── screenshots/
│
├── requirements.txt
│
└── README.md
```

---

# ⚙ Installation

## Clone the Repository

```bash
git clone https://github.com/IleeshaUdari/Support-IQ-AI-Ticket-Triage--AI-Engineering.git
```

Navigate into the project directory:

```bash
cd Support-IQ-AI-Ticket-Triage--AI-Engineering
```

## Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

Windows:

```bash
venv\Scripts\activate
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ▶ Run Application

## Start FastAPI Backend

```bash
uvicorn api.main:app --reload
```

Backend:

```text
http://localhost
