# System Architecture

## 1. High-Level Architecture


```
┌─────────────────────────────────────────────────────────┐
│                    CLIENT (Browser)                     │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐                │
│  │ Reader  │  │ Author  │  │  Admin  │                │
│  └────┬────┘  └────┬────┘  └────┬────┘                │
└───────┼────────────┼────────────┼───────────────────────┘
        │            │            │
        └────────────┴────────────┘
                     │ HTTP/HTML
                     ▼
┌─────────────────────────────────────────────────────────┐
│              DJANGO APPLICATION (:8000)                 │
│  ┌──────────────────────────────────────────────────┐  │
│  │                  Views Layer                      │  │
│  ├──────────────────────────────────────────────────┤  │
│  │              Service Layer                        │  │
│  │  ┌────────────┐ ┌────────────┐ ┌──────────────┐  │  │
│  │  │ APIClient  │ │  Factory   │ │   Mediator   │  │  │
│  │  │ (Singleton)│ │ (Factory)  │ │  (Mediator)  │  │  │
│  │  └────────────┘ └────────────┘ └──────────────┘  │  │
│  ├──────────────────────────────────────────────────┤  │
│  │              Django ORM                           │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────┬───────────────────────────────────┘
                      │ HTTP/JSON (X-API-KEY)
                      ▼
┌─────────────────────────────────────────────────────────┐
│               FLASK REST API (:5000)                    │
│  ┌──────────────────────────────────────────────────┐  │
│  │              Routes Layer                         │  │
│  ├──────────────────────────────────────────────────┤  │
│  │          API Key Middleware                       │  │
│  ├──────────────────────────────────────────────────┤  │
│  │              SQLAlchemy ORM                       │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────┬───────────────────────────────────┘
                      │
        ┌─────────────┴─────────────┐
        ▼                           ▼
┌───────────────┐           ┌───────────────┐
│   Django DB   │           │   Flask DB    │
│  (Gameplay)   │           │  (Content)    │
└───────────────┘           └───────────────┘
```

## 2. Component Details

### 2.1 Django Application Components

| Component | Responsibility |
|-----------|----------------|
| `accounts/` | User auth, registration, profiles |
| `stories/` | Browse and play stories |
| `author/` | Story creation and management |
| `gameplay/` | Play tracking, statistics |
| `community/` | Ratings, comments |
| `moderation/` | Admin tools, reports |
| `core/services/` | Design patterns implementation |

### 2.2 Flask API Components

| Component | Responsibility |
|-----------|----------------|
| `models/` | Story, Page, Choice entities |
| `routes/` | REST endpoints |
| `schemas/` | Request/response validation |
| `middleware/` | API key authentication |

## 3. Data Flow Diagrams

### 3.1 Story Creation Flow

```
Author → Django Form → StoryFactory → APIClient → Flask API → 
Database
                            │
                            └── Validates & structures data
```

### 3.2 Gameplay Flow

```
Reader → Django View → GameMediator → APIClient → Flask API
              │              │
              │              ├── Coordinates components
              │              ├── Handles dice rolls
              │              └── Saves with Memento
              │
              └── Records Play in Django DB




## 2. Component Details

### 2.1 Django Application Components

| Component | Responsibility |
|-----------|----------------|
| `accounts/` | User auth, registration, profiles
| `stories/` | Browse and play stories |
| `author/` | Story creation and management |
| `gameplay/` | Play tracking, statistics |
| `community/` | Ratings, comments |
| `moderation/` | Admin tools, reports |
| `core/services/` | Design patterns 
implementation |

### 2.2 Flask API Components

| Component | Responsibility |
|-----------|----------------|
| `models/` | Story, Page, Choice entities |
| `routes/` | REST endpoints |
| `schemas/` | Request/response validation |
| `middleware/` | API key authentication |

## 3. Data Flow Diagrams

### 3.1 Story Creation Flow

```
Author → Django Form → StoryFactory → APIClient →
Flask API → Database
                            │
                            └── Validates & 
structures data
```

### 3.2 Gameplay Flow

```
Reader → Django View → GameMediator → APIClient →
Flask API
              │              │
              │              ├── Coordinates 
components
              │              ├── Handles dice rolls
              │              └── Saves with Memento
              │
              └── Records Play in Django DB