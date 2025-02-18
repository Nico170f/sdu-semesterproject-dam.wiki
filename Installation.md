# Installation Guide

## Prerequisites
Before installing the API, ensure you have the following dependencies installed:

- **Operating System:** Windows, macOS, Linux
- **.NET SDK:** .NET 9
- **Database:** PostgreSQL server running locally
- **Other dependencies:** *XXXXXX*

## Installation Steps

### 1. Clone the Repository
```sh
git clone https://github.com/Nico170f/sdu-semesterproject-dam
cd sdu-semesterproject-dam
```

### 2. Update appsettings.Development.json
You need to insert the PostgreSQL connection details in order to connect to the database
```sh
{
bla bla bla
}
```

### 3. Install Dependencies
Run the following command to install required dependencies:
```sh
dotnet restore
```

### 4. Build and Run the Application
```sh
dotnet build
dotnet run
```

### 5. Verify Installation
```sh
curl http://localhost:XXXX/api/health
```