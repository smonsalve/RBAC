

https://medium.com/@bhagyarana80/how-i-built-a-role-based-access-control-system-with-fastapi-and-pydantic-2c49e967efb0


## Tech Stack

FastAPI: For building high-performance APIs with async support
Pydantic: For data validation and role enforcement through models
JWT (JSON Web Tokens): For stateless user authentication
OAuth2PasswordBearer: For token-based authentication
Dependency Injection: For injecting user roles/permissions cleanly



# Code Example

## 🧩 Step 1: Define User Roles with Enums


'''

from enum import Enum

class Role(str, Enum):
    ADMIN = "admin"
    EDITOR = "editor"
    VIEWER = "viewer"


'''
## 🧍‍♂️ Step 2: Create the Pydantic User Model


from pydantic import BaseModel

class User(BaseModel):
    username: str
    role: Role


## 🔐 Step 3: Simulate a JWT Authentication System


from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

def get_current_user(token: str = Depends(oauth2_scheme)) -> User:
    # Fake decode
    if token == "admin-token":
        return User(username="admin_user", role=Role.ADMIN)
    elif token == "editor-token":
        return User(username="editor_user", role=Role.EDITOR)
    elif token == "viewer-token":
        return User(username="viewer_user", role=Role.VIEWER)
    else:
        raise HTTPException(status_code=401, detail="Invalid token")



## 🎯 Step 4: Write Role-Based Dependency

def role_required(required_roles: list[Role]):
    def wrapper(user: User = Depends(get_current_user)):
        if user.role not in required_roles:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Access denied for role: {user.role}"
            )
        return user
    return wrapper


## 🛡️ Step 5: Protect Routes


from fastapi import FastAPI

app = FastAPI()

@app.get("/admin/dashboard")
def admin_dashboard(user: User = Depends(role_required([Role.ADMIN]))):
    return {"message": f"Welcome to admin dashboard, {user.username}"}

@app.get("/editor/section")
def editor_section(user: User = Depends(role_required([Role.ADMIN, Role.EDITOR]))):
    return {"message": f"Welcome editor {user.username}"}



## 🧪 Bonus: Test Your Access Logic
