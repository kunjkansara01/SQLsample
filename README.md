# Hospital Management System

A comprehensive Hospital Management System built with SQL Server and Python that provides database management and a user-friendly GUI interface for managing hospital operations.

## 📋 Project Overview

This project implements a complete hospital management system with:
- **Database Schema**: Comprehensive SQL Server database design with tables for Doctors, Staff, Patients (Inpatient/Outpatient), Lab tests, Billing, and Rooms
- **Python GUI Application**: Tkinter-based graphical interface for querying and managing hospital data
- **SQL Queries**: Pre-built queries for common hospital operations

## 🏗️ Project Structure

```
Hospital-management-system-main/
├── README.md                  # Project documentation
├── Project_DBMS.py           # Main Python application with GUI
├── hospital_all_queries.sql  # All SQL queries (DDL, DML, joins, views)
├── SQLQuery1_Create.sql      # Database schema creation scripts
└── SQLQuery2_Insert.sql      # Initial data insertion scripts
```

## 🗄️ Database Schema

### Tables

1. **Doctor** - Hospital doctors with their specializations
   - Doctor_id, Doctor_name, Department

2. **Staff** - Hospital staff members
   - s_id, s_name, NID (National ID), salary

3. **Inpatient** - Patients admitted to the hospital
   - patient_id, name, gender, address, room_no, date_of_admit, date_of_discharge, advance, lab_no, Doctor_id, disease

4. **Outpatient** - Patients visiting for outpatient care
   - patient_id, date, lab_no

5. **Lab** - Laboratory test records
   - lab_no, patient_id, weight, Doctor_id, date, category, patient_type, amount

6. **Room** - Hospital rooms
   - room_no, room_type, status, patient_id

7. **Bill** - Patient billing information
   - bill_no, patient_id, patient_type, doctor_charge, medicine_charge, operation_charge, nursing_charge, lab_charge, bill

## 🚀 Features

### Database Operations
- ✅ Create tables and schema
- ✅ Insert sample data
- ✅ Complex SQL queries with JOINs
- ✅ Aggregate functions (COUNT, AVG, MAX)
- ✅ Database views
- ✅ Update and Delete operations
- ✅ Filtering and sorting

### Python GUI Application
- Select and query any hospital table
- Execute custom SQL queries
- Display results in a text area
- User-friendly Tkinter interface

## 💻 Technical Stack

- **Database**: Microsoft SQL Server 2019+
- **Language**: Python 3.7+
- **GUI Framework**: Tkinter
- **Database Driver**: pyodbc (ODBC Driver 17 for SQL Server)

## 📋 Prerequisites

Before running this project, ensure you have:
- Microsoft SQL Server installed and running
- Python 3.7 or higher installed
- Required Python packages:
  ```
  pyodbc
  ```

## 🛠️ Installation & Setup

### 1. SQL Server Setup
- Create a database named `Hospital`
- Execute the SQL scripts in the following order:
  ```sql
  -- First, run SQLQuery1_Create.sql to create tables
  -- Then, run SQLQuery2_Insert.sql to insert initial data
  -- Finally, run hospital_all_queries.sql for additional queries and views
  ```

### 2. Python Dependencies
```bash
pip install pyodbc
```

### 3. Configure Database Connection
Edit `Project_DBMS.py` and update the connection parameters:
```python
server = 'YOUR_SERVER_NAME\\SQLEXPRESS'  # Update with your SQL Server instance
database = 'Hospital'
```

## 📖 Usage

### Running the GUI Application
```bash
python Project_DBMS.py
```

The application provides two ways to query the database:
1. **Select Table**: Choose from a dropdown menu and execute predefined queries
2. **Custom Query**: Enter your own SQL query and execute it

### Sample SQL Queries

Get all Cardiologists:
```sql
SELECT * FROM Doctor WHERE dept='Cardiology';
```

Get staff with salary > 60,000:
```sql
SELECT * FROM Staff WHERE salary > 60000.00;
```

Get patients admitted in March 2024:
```sql
SELECT * FROM Inpatient WHERE date_of_admit BETWEEN '2024-03-01' AND '2024-03-31';
```

Get doctors treating heart disease patients:
```sql
SELECT * FROM Doctor 
WHERE Doctor_id IN (
    SELECT Doctor_id FROM Inpatient 
    WHERE disease LIKE '%Heart%'
);
```

## 📊 Key Queries Included

- Doctor specialization lookup
- Staff salary analysis
- Patient admission reports
- Lab test results
- Billing calculations
- Room occupancy status
- Patient-Doctor relationships (JOINs)
- Aggregate statistics (AVG, MAX, COUNT)

## 🔒 Database Views

The project includes useful views:
- `InpatientsPerDoctor` - Count of inpatients treated by each doctor
- `NumLabReports` - Number of lab reports per patient

## 📝 Notes

- The database connection uses Windows Authentication (Trusted Connection)
- Sample data includes diverse patient records, medical professionals, and billing information
- All timestamps are in YYYY-MM-DD format

## 👤 Author

Kunj Kansara

## 📄 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements.

## 📞 Support

For issues or questions, please open an issue in the GitHub repository.

---

**Last Updated**: November 2024
