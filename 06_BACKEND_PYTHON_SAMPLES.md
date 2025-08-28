# Code Samples: Python Backend

## 1. Directory Structure

```

/project\_name
/api
/v1
/endpoints
/user\_endpoints.py
/schemas
/user\_schemas.py
/services
/user\_service.py
/repositories
/user\_repository.py
/core
/config.py
/main.py
/tests
/test\_user\_service.py
/pyproject.toml

```

## 2. FastAPI Endpoint with Pydantic Schema

Pydantic models define the schema for validation and serialization.

```python
# project_name/api/v1/schemas/user_schemas.py
from pydantic import BaseModel, EmailStr

class UserCreate(BaseModel):
    email: EmailStr
    name: str

class User(BaseModel):
    id: int
    email: EmailStr
    name: str

    class Config:
        orm_mode = True

# project_name/api/v1/endpoints/user_endpoints.py
from fastapi import APIRouter, Depends
from ...services.user_service import UserService
from .schemas import User, UserCreate

router = APIRouter()

# Dependency injection for the service
def get_user_service():
    return UserService()

@router.post("/users/", response_model=User, status_code=201)
async def create_user(
    user_in: UserCreate, 
    service: UserService = Depends(get_user_service)
):
    user = await service.create_user(user_in)
    return user
```

## 3. Pytest Unit Test for a Service

Pytest fixtures and `unittest.mock` are used to test the service in isolation.

```python
# tests/test_user_service.py
import pytest
from unittest.mock import AsyncMock
from project_name.services.user_service import UserService
from project_name.repositories.user_repository import UserRepository

@pytest.fixture
def mock_user_repo():
    return AsyncMock(spec=UserRepository)

@pytest.mark.asyncio
async def test_create_user(mock_user_repo):
    service = UserService(user_repository=mock_user_repo)
    user_data = {"email": "test@example.com", "name": "Test"}
    
    mock_user_repo.get_by_email.return_value = None
    mock_user_repo.create.return_value = {"id": 1, **user_data}
    
    new_user = await service.create_user(user_data)
    
    assert new_user["email"] == user_data["email"]
    mock_user_repo.get_by_email.assert_called_once_with(email=user_data["email"])
    mock_user_repo.create.assert_called_once()
```
