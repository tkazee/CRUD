
  CRUD Users project, targeting .NET 9 and C# 13.0.

# Blazor CRUD Users

A simple Blazor application for managing users with Create, Read, Update, and Delete (CRUD) functionality.

## Features

- List users
- Create new users
- Edit existing users
- Delete users

## Technologies

- Blazor (Server-side)
- .NET 9
- C# 13.0
- Entity Framework Core (if using a database)
- Bootstrap (for UI styling)

## Getting Started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- Visual Studio 2022 (recommended)

### Setup

1. **Clone the repository:**
	Clone this Repo using cmd
   

2. **Restore dependencies:**

    - Open a terminal or command prompt in the project directory.
    - Run the following command to restore NuGet packages:

        dotnet restore

    This will download and install all required dependencies specified in your project files.




3. **Run the application:**
   
    - Open a terminal or command prompt in the project directory.
    - Execute the following command to build and start the application:

        dotnet run

    - Wait for the application to start. The terminal will display the local URL (e.g., https://localhost:5001).



4. **Open in browser:**
   Navigate to `https://localhost:5001` (or the port shown in the console).

### Database Setup (Optional)

If using Entity Framework Core:

    - Update the connection string in `appsettings.json`.
    - Run migrations:
  

## Project Structure

    - `Pages/Users/` – Razor pages for user CRUD operations
    - `Data/` – Data models and context (if applicable)
    - `wwwroot/` – Static files

## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.


   