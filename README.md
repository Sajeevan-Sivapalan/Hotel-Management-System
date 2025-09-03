# Hotel Management System (Windows Forms, C#)

A Windows-based **Hotel Management System (HMS)** built with **C# (.NET Framework, WinForms)** and **Microsoft SQL Server**.  
It streamlines hotel operations with modules for login, rooms, reservations, food packages, customers, and billing/receipt printing.

## ✨ Features
- **Login & Roles**: Validates credentials; routes to a manager dashboard (owner role stubbed for future).
- **Manager Dashboard**: Central navigation to all modules.
- **Rooms**: Add/update/delete rooms; view status and cost.
- **Reservations**: Book rooms with food & service packages; auto-generate Booking IDs; total/advance/remaining calculations.
- **Food Packages**: CRUD operations for hotel meal plans.
- **Customers**: View and update customer details tied to bookings.
- **Billing**: View booking history; finalize payment; print receipts.

## 🧰 Technologies
- **Language/Framework**: C# with .NET Framework (Windows Forms)
- **Database**: Microsoft SQL Server
- **Data Access**: ADO.NET (`SqlConnection`, `SqlCommand`, `SqlDataAdapter`)
- **Printing**: `System.Drawing.Printing`
- **IDE**: Visual Studio

## 🗂 Project Structure (key files)
```
Project_HMS/
├─ DataAccess.cs           # Central ADO.NET helper
├─ Program.cs              # App entry (Login form)
├─ Login.cs                # Authentication screen
├─ ManagerDashboard.cs     # Main navigation hub
├─ AddRoom.cs(.Designer)   # Room management
├─ FoodMenu.cs             # Food package management
├─ Reservation.cs          # Booking workflow + cost calc
├─ CustomerDetails.cs      # Customer info edit
├─ BillHistory.cs          # Billing / receipt printing
└─ (ExtraService.cs)       # Referenced but not provided
```

## 🗄 Database Overview
> The project expects a SQL Server database named `Project_HMS`.  
> **Important:** The provided `DataAccess.cs` uses a hardcoded connection string; see _Security_ below to move this to config/env.

**Suggested minimal schema (inferred from code):**
```sql
-- Users / Login
CREATE TABLE [login] (
  UId INT PRIMARY KEY,
  UserName NVARCHAR(100) NULL,
  Password NVARCHAR(200) NOT NULL,
  Role NVARCHAR(50) NOT NULL  -- e.g., 'Owner', 'Manager'
);

-- Rooms
CREATE TABLE [Room] (
  RId INT PRIMARY KEY,
  Category NVARCHAR(100) NOT NULL,
  IsBooked NVARCHAR(10) NOT NULL DEFAULT 'No',  -- 'Yes' / 'No'
  RoomCost DECIMAL(18,2) NOT NULL,
  BId INT NULL
);

-- Food packages
CREATE TABLE [FoodPackage] (
  FId INT PRIMARY KEY,
  FName NVARCHAR(120) NOT NULL,
  FPackageCost DECIMAL(18,2) NOT NULL
);

-- Service packages
CREATE TABLE [ServicePackage] (
  SId INT PRIMARY KEY,
  SName NVARCHAR(120) NULL,
  SPackageCost DECIMAL(18,2) NOT NULL
);

-- Bookings
CREATE TABLE [Booking] (
  BId INT PRIMARY KEY,
  RId INT NOT NULL FOREIGN KEY REFERENCES Room(RId),
  CheckIn DATETIME NOT NULL,
  CheckOut DATETIME NOT NULL,
  FId INT NULL FOREIGN KEY REFERENCES FoodPackage(FId),
  SId INT NULL FOREIGN KEY REFERENCES ServicePackage(SId),
  CName NVARCHAR(120) NOT NULL,
  CAdd NVARCHAR(200) NOT NULL,
  CPhone NVARCHAR(40) NOT NULL,
  CNID NVARCHAR(80) NOT NULL,
  Total DECIMAL(18,2) NOT NULL,
  Advance DECIMAL(18,2) NOT NULL,
  Remaining DECIMAL(18,2) NOT NULL
);
```

> You can adjust data types and constraints to your needs. The code assumes IDs are numeric and sometimes auto-incremented manually in the UI (e.g., next `MAX(Id)+1`).

## ⚙️ Setup & Run
1. **Clone** the repository.
2. Open the solution in **Visual Studio** (Windows).
3. Create the SQL Server database `Project_HMS` and tables (see above).  
4. **Configure the connection string** (see next section).  
5. Press **F5** to build & run. The app starts at the **Login** form.

## 🔐 Security & Configuration
- **Do not hardcode secrets**. Move the connection string out of `DataAccess.cs` into `App.config`:
  ```xml
  <configuration>
    <connectionStrings>
      <add name="ProjectHmsDb"
           connectionString="Data Source=.;Initial Catalog=Project_HMS;Integrated Security=True" />
    </connectionStrings>
  </configuration>
  ```
  And use it in code:
  ```csharp
  var cs = ConfigurationManager.ConnectionStrings["ProjectHmsDb"].ConnectionString;
  this.Sqlcon = new SqlConnection(cs);
  ```
- For SQL authentication, prefer **environment variables** or **User Secrets** (for .NET Core) and never commit credentials.
- This repo includes a `.gitignore` to avoid committing build output, local DBs, and user-specific settings.

## 🧪 Notes & Limitations
- SQL queries are constructed via string concatenation in several places; consider **parameterized queries** to prevent SQL injection and to handle types safely.
- ID generation is handled in the UI; consider using **IDENTITY** columns or sequences for robustness.
- The **Owner** role is referenced but not yet implemented in the UI workflow.
- `ExtraService` form is referenced in the dashboard but not present in this code snapshot.
