```mermaid
classDiagram
    %% Domain Entities
    class ApplicationUser {
        +string FirstName
        +string LastName
        +string RefreshToken
        +bool Banned
        +int LockoutMultiplier
    }
    class ApplicationRole {
        +string Description
    }

    %% Controllers
    class AuthController {
        +Register()
        +Login()
        +ConfirmEmail()
        +ChangePassword()
    }
    class RoleController {
        +AddRole()
        +EditRole()
        +AssignRoleToUser()
        +AddClaimToRole()
    }

    %% Service Interfaces
    class IUserService {
        <<interface>>
        +RegisterAsync()
        +LoginAsync()
        +BanAccountAsync()
    }
    class IRolesService {
        <<interface>>
        +AddRoleAsync()
        +AddUserToRoleAsync()
        +GetRolesHavingClaimAsync()
    }
    class ITokenService {
        <<interface>>
        +GenerateToken()
        +GenerateRefreshToken()
    }

    %% Relationships
    AuthController --> IUserService : Uses
    RoleController --> IRolesService : Uses
    IUserService --> ITokenService : Uses
    IUserService --> ApplicationUser : Manages
    IRolesService --> ApplicationRole : Manages