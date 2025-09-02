## Gamora

A Game Management Web Application with full CRUD operations for games, categories, and devices. Built using ASP.NET Core MVC with Entity Framework Core and SQL Server.

### Features
- Create, read, update, and delete games
- Categorize games and assign supported devices (many-to-many)
- Server-side validation for file uploads (size and allowed extensions)
- Clean separation of concerns with Controllers, Services, ViewModels, and Data layers

### Tech Stack
- **Backend**: ASP.NET Core 8.0 MVC (C#)
- **ORM**: Entity Framework Core (SQL Server provider)
- **Database**: Microsoft SQL Server
- **Frontend**: Razor Views, HTML, CSS, JavaScript
- **UI Libraries**: Bootstrap Icons, Select2, SweetAlert2 (managed via LibMan)
- **Build/Tools**: .NET SDK 8, LibMan

### Architecture
- **Controllers**: Handle HTTP requests and route to services
- **Services**: Business logic via `IGamesService`, `ICategoriesService`, `IDevicesService`
- **Data**: `ApplicationDbContext` with EF Core and migrations
- **Models**: Domain entities (`Game`, `Category`, `Device`, `GameDevice`, etc.)
- **ViewModels**: Form models for create/edit flows
- **Validation**: Custom attributes (`AllowedExtensionsAttribute`, `MaxFileSizeAttribute`)

### Project Structure
```
Gamora/
  GameZone.sln
  Gamora/
    Controllers/        # Games and Home controllers
    Data/               # ApplicationDbContext
    Models/             # Domain entities
    Services/           # Interfaces and implementations for business logic
    ViewModels/         # Create/Edit form models
    Views/              # Razor views (Games, Shared, Home)
    Settings/           # File settings
    Attributes/         # Validation attributes for uploads
    wwwroot/            # Static assets (css, js, lib, images)
    Program.cs          # App configuration and middleware
    libman.json         # Frontend library management
    appsettings*.json   # Configuration (incl. connection string)
```
