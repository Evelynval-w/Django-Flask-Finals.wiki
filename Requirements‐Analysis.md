# Requirements Analysis

## 1. Problem Statement

### 1.1 Context
Create a web application inspired by "Choose Your 
Own Adventure" books where:
- **Authors** create interactive stories made of 
pages (scenes) and choices
- **Readers** play stories by selecting choices and
reaching endings
- The application provides saving features and 
statistics

### 1.2 Justification for Two-App Architecture

| Concern | Flask API | Django App |
|---------|-----------|------------|
| **Data Type** | Static story content | Dynamic 
user sessions |
| **Operations** | CRUD on stories | Complex 
gameplay logic |
| **Scaling** | Scale reads independently | Scale 
writes independently |
| **Security** | API key protection | Session-based
auth |
| **Caching** | Aggressive caching | Real-time 
updates |

**Why not a single app?**
- Separation of concerns: content ≠ gameplay
- Independent deployment and scaling
- Clearer data ownership
- Easier testing and maintenance

## 2. Functional Requirements

### Level 10 (MVP)
- [ ] Create/edit/publish stories
- [ ] Create pages and choices
- [ ] Navigation: start → choices → next page → 
ending
- [ ] Public list of published stories
- [ ] Play a story (fetch from Flask API)
- [ ] Store Play record on ending (anonymous)
- [ ] Basic statistics: plays per story, endings 
reached

### Level 13 (Advanced Gameplay)
- [ ] Search/filter stories by title and tags
- [ ] Named endings with labels
- [ ] Ending distribution percentages
- [ ] Auto-save progression (cookie/session)
- [ ] Draft vs Published visibility
- [ ] Preview mode for drafts

### Level 16 (Security)
- [ ] User registration and login
- [ ] Roles: Reader, Author, Admin
- [ ] Authors can only edit OWN stories
- [ ] Readers see only their history
- [ ] X-API-KEY protection for write endpoints
- [ ] Admin can suspend stories

### Level 18 (Community)
- [ ] Ratings (1-5 stars) with comments
- [ ] Report system with reasons
- [ ] Story tree visualization
- [ ] Player path visualization
- [ ] Illustrations support
- [ ] Random events (dice rolls)

## 3. Non-Functional Requirements

| Requirement | Target | Justification |
|-------------|--------|---------------|
| Response Time | < 500ms | Good UX |
| Availability | 99% | Academic deadline |
| Security | API key + session auth | Protect 
content |
| Scalability | 100 concurrent users | Classroom 
demo |
| Maintainability | Modular design | Future 
updates |

## 4. User Stories

### Reader Stories
- As a reader, I want to browse published stories 
so I can find something to play
- As a reader, I want to save my progress so I can 
continue later
- As a reader, I want to see my play history so I 
can track my adventures
- As a reader, I want to rate stories so I can 
share my opinion

### Author Stories
- As an author, I want to create stories so I can 
share my creativity
- As an author, I want to preview drafts so I can 
test before publishing
- As an author, I want to see statistics so I can 
know how my story performs

### Admin Stories
- As an admin, I want to suspend inappropriate 
stories so I can maintain quality
- As an admin, I want to view reports so I can 
address user concerns