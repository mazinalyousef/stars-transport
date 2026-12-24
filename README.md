# Sters Transport

## Overview
Desktop application for managing transport/postal operations: agents, branches, cities, countries, currencies, client codes, invoices, labels, shipments, and reporting. Used by branch staff and administrators to run day-to-day transport/logistics workflows.

## Tech Stack
- .NET Framework 4.5.2
- WPF (XAML-based UI)
- SQL Server with Entity Framework 6.2.0
- Key libraries: Newtonsoft.Json, ZXing.Net (barcode/QR), ToastNotifications, itextsharp (PDF), Microsoft.SqlServer.SqlManagementObjects, Microsoft Office Interop (Excel), System.Windows.Controls.DataVisualization.Toolkit

## Key Modules & Features
- Authentication: login, password change/recovery
- Dashboard & navigation (MainWindow)
- Admin: users, branches, cities, countries, currencies
- Agents & agent pricing management
- Client codes with Excel import
- Invoices & invoice preview
- Labels management & label preview
- Shipments sending & sender summaries
- Reporting: dashboards, EU reports, overview reports
- Settings & DB connection configuration
- Barcode/QR generation (ZXing)

## Architecture / Structure
Single WPF project (StersTransport) layered by folders:
- Models / DataAccess / BusinessLogic
- Presentation / PresentationModels
- UI / UIModels / CustomeControls / Converters
- Helpers / GlobalData / Enumerations / AttachedProperties
- ReportsModels / ResourceDictionaries / Resources