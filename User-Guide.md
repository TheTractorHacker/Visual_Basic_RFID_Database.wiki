# **RFID Attendance User Guide**

This guide will help you get started with **RFID Attendance**, covering everything from installation to initial setup and daily use.

---

## **Installation**

### 1. Download the Installer
- Navigate to the [Releases](https://github.com/TheTractorHacker/Visual_Basic_RFID_Database/releases) page.
- Download the latest version of the **RFID Attendance** installer.

### 2. Run the Installer
- Locate and double-click the downloaded `RFID_Attendance_Setup.exe` file.
- Follow the on-screen instructions to complete the installation.
- Carefully review and accept the License Agreement to proceed.

### 3. Launch the Software
- After installation, launch RFID Attendance from:
  - The **Start Menu**, or
  - The **Desktop shortcut**.

---

## **First Startup Configuration**

1. **Database Setup**
   - On the first launch, the software will prompt you to configure the database connection.
   - Enter the following required details:
     - **IP Address:** The database server's IP address (e.g., `localhost` or a specific server IP).
     - **Username:** Your database username.
     - **Password:** The password for the database user.
     - **Database Name:** The name of the database to be used for RFID Attendance.
   - Click **Save** to finalize the configuration. The application will then initialize the connection.

2. **Web Interface Configuration**
   - Navigate to the **web files directory** (located in the `Data` folder on your desktop).
   - Open the `.env` file using a text editor.
   - Update the following fields:
     - `DB_HOST`: The database server IP address.
     - `DB_USER`: Your database username.
     - `DB_PASSWORD`: Your database password.
     - `DB_NAME`: The database name used by RFID Attendance.
   - Save the `.env` file and ensure your web server is set up to host the application.

---

## **Daily Use**

### 1. Adding Students and Classes
- Use the **User Management** feature to:
  - Add new students.
  - Assign RFID cards or Student IDs.
  - Organize classes and manage attendance groups.

### 2. Logging Attendance
- Use the **RFID Scanner** to log attendance in real time.
- Alternatively, input Student IDs manually for cases where RFID tags are unavailable.

### 3. Generating Reports
- Use the **Reports** feature to:
  - Filter attendance by date range, class, or student.
  - Export reports in Excel or PDF format for record-keeping.

---

## **System Requirements**

| **Component**       | **Minimum Requirements**              |
|----------------------|---------------------------------------|
| **Operating System** | Windows 10 or later                  |
| **Processor**        | 1 GHz or faster                      |
| **Memory**           | 2 GB RAM or more                     |
| **Storage**          | 100 MB of available disk space       |
| **Framework**        | .NET Framework 4.6.1 or later        |
| **Database**         | SQL-compatible database (e.g., MySQL, MariaDB, SQLite) |
| **Web Server**       | Apache or any PHP-compatible server  |

---

## **Troubleshooting**

### Database Connection Issues
- Verify that the database server is running and that the IP address, username, password, and database name are correct.
- Ensure the `.env` file is correctly configured for the web interface.

### RFID Reader Not Detected
- Confirm the RFID reader is properly connected via USB.
- Ensure the RFID reader is recognized as a keyboard input device.

### Installation Errors
- Ensure you have administrative privileges during installation.
- Verify that your system meets the minimum requirements.

---

For additional support, please visit the [Documentation](https://github.com/TheTractorHacker/Visual_Basic_RFID_Database/docs) or contact the support team.
