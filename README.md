ls# DevShowCase

A modern portfolio management web application built with .NET 10, featuring a Blazor WebAssembly frontend and ASP.NET Core Web API backend with JWT authentication.

## 🏗️ Architecture

This is a full-stack application consisting of three main projects:

- **DevShowCase.API** - ASP.NET Core Web API backend with SQL Server database
- **DevShowCase.Client** - Blazor WebAssembly frontend with MudBlazor UI
- **DevShowCase.Shared** - Shared models and DTOs between client and API

## ✨ Features

### Authentication & Authorization
- JWT-based authentication system
- User registration and login
- Role-based authorization
- Secure token management

### Portfolio Management
- Projects showcase with details and links
- Work experience tracking
- Education history
- Skills and competencies management
- Tech stack and languages
- License management

### User Profile
- Personal information management
- Social links integration
- About me section
- Customizable themes

### Contact System
- Contact form for visitors
- Message management

### Admin Dashboard
- Statistics and analytics
- User management
- Content moderation

## 🛠️ Technology Stack

### Backend
- **.NET 10** - Latest .NET framework
- **ASP.NET Core Web API** - RESTful API
- **Entity Framework Core** - ORM with SQL Server
- **ASP.NET Core Identity** - User management
- **JWT Authentication** - Secure token-based auth
- **Serilog** - Structured logging
- **Swagger/OpenAPI** - API documentation

### Frontend
- **Blazor WebAssembly** - Client-side web framework
- **MudBlazor** - Material Design component library
- **Blazored.LocalStorage** - Local storage management
- **ASP.NET Core Components Authorization** - Auth integration

### Development Tools
- **Entity Framework Core Migrations** - Database versioning
- **Developer certificates** - HTTPS development

## 🚀 Getting Started

### Prerequisites
- .NET 10 SDK
- SQL Server or SQL Server Express
- Visual Studio 2022 or Visual Studio Code

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone [repository-url]
   cd DevShowCaseSolution
   ```

2. **Database Setup**
   - Create a SQL Server database
   - Update connection string in `appsettings.json`
   - Run database migrations:
     ```bash
     dotnet ef database update --project src/DevShowCase.API
     ```

3. **Configure JWT Settings**
   - Update JWT settings in `appsettings.json`:
     ```json
     "Jwt": {
       "Key": "your-secret-key",
       "Issuer": "your-issuer",
       "Audience": "your-audience"
     }
     ```

4. **Run the Application**
   - For development, run both projects:
     ```bash
     # Start the API
     dotnet run --project src/DevShowCase.API
   
     # Start the Client (in another terminal)
     dotnet run --project src/DevShowCase.Client
     ```

   - Or use Visual Studio to set both projects as startup projects

5. **Access the Application**
   - Client application: `https://localhost:7001`
   - API documentation: `https://localhost:7180/swagger`

## 📁 Project Structure

```
src/
├── DevShowCase.API/
│   ├── Controllers/          # API endpoints
│   ├── Data/                # Database context and seeding
│   ├── Models/              # Entity models
│   ├── Services/            # Business logic services
│   ├── Migrations/          # Database migrations
│   └── Program.cs           # Application entry point
├── DevShowCase.Client/
│   ├── Services/            # Client-side services
│   ├── Shared/              # Shared components
│   ├── Layout/              # Page layouts
│   ├── wwwroot/            # Static assets
│   └── Program.cs           # Client application setup
└── DevShowCase.Shared/
    ├── DTOs/               # Data transfer objects
    └── Models/             # Shared models
```

## 🔧 Configuration

### Database Connection
Update the connection string in `src/DevShowCase.API/appsettings.json`:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=your-server;Database=DevShowCase;Trusted_Connection=true;TrustServerCertificate=true;"
  }
}
```

### CORS Settings
The API is configured to allow requests from the Blazor client during development. For production, update the CORS policy in `Program.cs`.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE.txt](LICENSE.txt) file for details.

## 🔐 Security Notes

- In production, set `RequireHttpsMetadata = true` in JWT configuration
- Use strong secrets for JWT keys
- Enable proper CORS policies for production domains
- Consider using environment variables for sensitive configuration

## 🐛 Troubleshooting

### Common Issues

1. **Database Connection Errors**
   - Verify SQL Server is running
   - Check connection string format
   - Ensure database permissions are correct

2. **JWT Authentication Issues**
   - Verify JWT configuration in appsettings.json
   - Check token expiration settings
   - Ensure proper HTTPS configuration

3. **CORS Issues**
   - Verify client URL in CORS policy
   - Check that both API and client are using HTTPS/HTTP consistently

4. **Build Errors**
   - Ensure .NET 10 SDK is installed
   - Run `dotnet restore` to restore packages
   - Clear bin/obj folders if needed

## 📞 Support

For issues, questions, or contributions, please use the repository's issue tracker or contact the development team.