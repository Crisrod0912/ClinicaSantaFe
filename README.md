# 🏥 Clínica Santa Fe

This project has been developed as a web application for Clínica Santa Fe. Its main goal is to implement a comprehensive management system to streamline clinical and administrative operations, improving organization and attention for staff and patients. The application allows administrative personnel, medical staff, and patients to interact within a unified platform, facilitating user registration, medical care management, and efficient handling of clinical records.

![ClinicaSantaFe](img/background_README.jpg)

## 🧩 Features

- 🛠️ **Administrative Management**
  - 📋 Management of clinical and administrative operations.
  - 🗂️ Organization and supervision of system records and workflows.
  - 📊 Access to administrative tools and general platform control.
- 🩺 **Medical Management**
  - 👨‍⚕️ Dedicated module for medical personnel and healthcare workflows.
  - 📅 Management of patient consultations, follow-ups, and clinical attention.
  - 🔗 Coordination between medical staff and patient records.
- 🧑🏻 **Patient Management**
  - 🗂️ Registration and management of patient profiles and personal information.
  - 🧾 Access to patient-oriented services and clinical information.
  - 🔍 Quick consultation of records within the platform.
- 🔑 **User Registration & Authentication**
  - 📝 Registration and login system for platform users.
  - 🔐 Role-based access control (Administrative, Medical, Patient).
  - 🛡️ Secure session handling and access validation.

## 🛠️ Technologies Used

- 🎨 **Frontend**: CSS, HTML, Javascript
- 💻 **Backend**: PHP
- 🗄️ **Database**: MySQL
- 🌐 **Server**: Apache
- 🧩 **Version Control**: Git

## ⚙️ Installation

### 🧰 Prerequisites

To run this project locally, you'll need to have the following installed:

- 🌍 A web browser (e.g., Firefox, Google Chrome, Microsoft Edge)
- 🛢️ [MySQL](https://www.mysql.com/products/workbench/) (database manager)
- 💻 [VSCode](https://code.visualstudio.com/) (open source code editor)
- 🚀 [XAMPP](https://www.apachefriends.org/es/index.html) (includes PHP, MySQL, and Apache)

### 🔧 Setup

1. 📥 Clone the repository:

    ```bash
    git clone https://github.com/Crisrod0912/ClinicaSantaFe.git
    ```

2. 🗃️ Set up the MySQL database:

- Open XAMPP and start **Apache** and **MySQL**.
- Go to **phpMyAdmin** by visiting `http://localhost/phpmyadmin` in your browser.
- Create a new database called `clinica_santafe`.
- Import the provided SQL file from the `clinica_santafe.sql` folder into the `clinica_santafe` database using phpMyAdmin.

3. ⚙️ Configure the project:

- Update the database connection settings in the configuration file inside `dbb.php` file:

   ```php
   class Database {
      private static $host = 'localhost';
      private static $dbname = 'santafe';
      private static $username = 'root';
      private static $password = 'your_password_here';
      private static $connection = null;

      public static function connect() {
          if (self::$connection === null) {
              try {
                  error_log("Intentando establecer la conexión a base de datos...");

                  self::$connection = new mysqli(self::$host, self::$username, self::$password, self::$dbname);

                  if (self::$connection->connect_error) {
                      error_log("Error de conexión MySQL: " . self::$connection->connect_error);
                      throw new Exception("Error de conexión a base de datos: " . self::$connection->connect_error);
                  }

                  if (!self::$connection->set_charset("utf8")) {
                      error_log("Error estableciendo charset UTF-8: " . self::$connection->error);
                  }

                  error_log("Conexión a base de datos exitosa.");

              } catch (Exception $e) {
                  error_log("Database connection error: " . $e->getMessage());
                  throw new Exception("Error de conexión a base de datos: " . $e->getMessage()
                  );
              }
          }

          return self::$connection;
      }

      public static function testConnection() {
          try {
              $conn = self::connect();
              $result = $conn->query("SELECT 1 as test");
              if ($result) {
                  return ['success' => true, 'message' => 'Conexión exitosa'];
              } else {
                  return ['success' => false,'message' => 'Error en query de pruebas: ' . $conn->error];
              }
          } catch (Exception $e) {
              return ['success' => false,'message' => 'Error de conexión: ' . $e->getMessage()];
          }
      }
    }

    if (basename($_SERVER['PHP_SELF']) == 'db.php') {
        header('Content-Type: application/json');
        echo json_encode(Database::testConnection());
    }
   ```

   Ensure the MySQL credentials and database name match your local setup.

4. ▶️ Start the XAMPP server:

   - Open the **XAMPP Control Panel** and click on "Start" for both Apache and MySQL.

5. 🌐 Access the platform by navigating to `http://localhost/ClinicaSantaFe/` in your browser.

> [!NOTE]
> **Project Owner / Developer** 👨🏻‍💻  
>- Cristopher Rodríguez Fernández 
***
