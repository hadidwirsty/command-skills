### Python
```python
# 1. Standard library
import json
import os
from datetime import datetime

# 2. Third-party packages (alphabetical)
import httpx
from fastapi import APIRouter, Depends
from pydantic import BaseModel

# 3. Internal modules (general → specific)
from app.core.config import settings
from app.services.requirement_service import RequirementService

# 4. Types (if using a separate types/schemas module)
from app.schemas.requirement import RequirementDto
```
