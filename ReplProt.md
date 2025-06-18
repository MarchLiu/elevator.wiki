
```python
from pydantic import BaseModel
from typing import Literal, Optional
from datetime import datetime

class Elevator(BaseModel):
    id: int
    scene_id: int
    maximum: int
    running: bool
    level: int
    direction: Literal["up", "down"]
    want_level: int
    current: dict[int, int] = Field(default_factory=dict)
    tick: int

class CallAction(BaseModel):
    id: int
    scene_id: int
    direction: Literal["up", "down"]
    level: int
    tick: int

class WantAction(BaseModel):
    id: int
    scene_id: int
    elevator_id: int
    want: int
    tick: int

class InToAction(BaseModel):
    id: int
    scene_id: int
    elevator_id: int
    level: int
    tick: int

class OutToAction(BaseModel):
    id: int
    scene_id: int
    elevator_id: int
    level: int
    tick: int
    
class Character(BaseModel):
    id: int
    scene_id: int
    level: int
    want: int

class Scene(BaseModel):
    id: int
    name: str
    description: str
```