# Design Patterns

## 1. Singleton Pattern - FlaskAPIClient

### Problem
Multiple Django views need to communicate with the Flask API. 
Creating new HTTP connections for each request is inefficient.

### Solution
Single instance of API client shared across all views.

### Implementation Location
`django_app/core/services/api_client.py`

### Code Structure
```python
class FlaskAPIClient:
    _instance = None
    _lock = Lock()
    
    def __new__(cls):
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:
                    cls._instance = super().__new__(cls)
                    cls._instance._initialize()
        return cls._instance
```

### Benefits
Reuses HTTP connection pool
Centralizes API key configuration
Consistent error handling
Thread-safe with lock
Easy to mock for testing

---

## 2. Factory Pattern - StoryFactory

### Problem
Creating stories with pages and choices involves complex valid
Different content types need consistent structure.

### Solution
Factory encapsulates creation logic and ensures valid objects.

### Implementation Location
`django_app/core/services/story_factory.py`

### Code Structure
```python
class StoryFactory:
    @staticmethod
    def create_story(title, description, author_id):
        # Validation
        if not title or len(title) < 3:
            raise ValidationError("Title too short")
        # Return structured dict
        return {'title': title.strip(), ...}
```

### Benefits
Encapsulates validation (DRY)
Consistent object structure
Easy to extend for new types
Centralized business rules

---

## 3. Mediator Pattern - GameMediator

### Problem
Gameplay involves multiple components (page display, choices, 
stats, auto-save) that need coordination without tight couplin

### Solution
Mediator coordinates all components through a central point.

### Implementation Location
`django_app/core/services/game_mediator.py`

### Code Structure
```python
class GameMediator:
    def __init__(self):
        self.api_client = get_api_client()
        self.dice_roller = DiceRoller()
        self.stats_tracker = StatsTracker()
        self.caretaker = SessionCaretaker()
    
    def make_choice(self, session_id, choice_id):
        # Coordinates all components
```

### Benefits
Decouples components
Single control point
Easy to add features
Simplifies testing

---

## 4. Memento Pattern - GameStateMemento

### Problem
Players need to save/restore progress without exposing interna
state structure.

### Solution
Memento captures state snapshots for storage and restoration.

### Implementation Location
`django_app/core/services/game_memento.py`

### Code Structure
```python
class GameStateMemento:
    def __init__(self, state: GameState):
        self._state = json.dumps(state.__dict__)
    
    def get_state(self) -> GameState:
        return GameState(**json.loads(self._state))
```

### Benefits
Preserves encapsulation
Serializable for database/cookie storage
Enables path visualization
Supports undo functionality
