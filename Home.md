Certainly! Here's a step-by-step guide on how to access the application:

1. **Install XAMPP:**
   Make sure XAMPP is installed on your PC. You can download it from the official website: [XAMPP](https://www.apachefriends.org/index.html).

2. **Check PHP Version:**
   Ensure that PHP version 5 and above is installed on your system. You can check your PHP version by running the following command in the command prompt:

   ```bash
   php -v
   ```

3. **Create a Database:**
   Open XAMPP and start the Apache and MySQL services. Then, create a new database in phpMyAdmin or any MySQL client tool.

4. **Import Database.sql:**
   Locate the `Database.sql` file in the `sql` folder of the application. Import this SQL file into the database you just created.

5. **Configure Database Connection:**
   Open the `config.php` file in the application's folder and set the database configuration parameters such as hostname, username, password, and database name.

   ```php
   // config.php

   $dbHost = "localhost";
   $dbUser = "your_username";
   $dbPassword = "your_password";
   $dbName = "your_database_name";
   ```

6. **Set Environment Variable:**
   Add the PHP executable path to the system environment variables. For example, set the path to `C:\xampp\php`.

7. **Run the Application:**
   Open the command prompt and navigate to the folder where your application is located. Run the following command:

   ```bash
   php -S localhost:3000
   ```

   This command starts a built-in PHP web server on `localhost:3000`.

8. **Access the Application:**
   Open a web browser and navigate to `http://localhost:3000` to access your application.

Ensure that all the mentioned steps are followed carefully to successfully set up and run the application. If any issues arise, double-check the configurations and make necessary adjustments.

---

**Important Notice: Application Placement**

To ensure proper functionality, please note that the application must reside in the root folder of the current domain. The web server should be configured to serve the application directly from the domain's root.

Please follow these steps:

1. **Move Application to Root:**
   Ensure that all the application files and folders are placed directly in the root directory of your web server.

2. **Configure Web Server:**
   Adjust your web server configuration to point to the root folder of your application. For Apache, this might involve updating the virtual host configuration.

3. **Restart Web Server:**
   After making changes, restart your web server to apply the configuration.

4. **Access the Application:**
   Once the application is correctly placed in the root folder and the web server is configured accordingly, you should be able to access the application directly from the domain.

If you encounter any issues or have questions, feel free to reach out for assistance. Thank you!
