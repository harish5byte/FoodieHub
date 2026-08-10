# FoodieHub - Online Food Ordering System
© 2026 Harish N. All rights reserved.

This project is published for portfolio and educational purposes.
Unauthorized copying, modification, redistribution, or commercial use
of the source code is not permitted without permission.

FoodieHub is a full-featured web application for online food ordering built with PHP, MySQL, HTML5, CSS3, and JavaScript.

### Key Features:
- **User Portal**: Food browsing by category/restaurant, shopping cart, order placement, order tracking & history.
- **Admin Panel**: Dashboard analytics, restaurant & menu item management, category controls, user order processing & status updates.

---

### Instructions: How to Run

1. Clone or download this repository into your local server directory (e.g., `htdocs` for XAMPP / `www` for WampServer/Laragon).
2. Start Apache and MySQL services from your control panel.
3. Open `http://localhost/phpmyadmin` in your web browser.
4. Create a new database named `foodiehub`.
5. Click **Import** and select the database file `DATABASE FILE/foodiehub.sql`.
6. Verify database credentials in `connection/connect.php`:
   ```php
   $servername = "localhost";
   $username   = "root";
   $password   = "";
   $dbname     = "foodiehub";
   ```
7. Open the application in your browser:
   - **Frontend**: `http://localhost/FoodieHub-GitHub/`
   - **Admin Panel**: `http://localhost/FoodieHub-GitHub/admin/`

---

### Admin Setup

To create an initial admin account, run the following SQL query in phpMyAdmin (inserting your desired username, password MD5 hash, and email):

```sql
INSERT INTO `admin` (`username`, `password`, `email`, `code`) 
VALUES ('admin', MD5('your_secure_password'), 'admin@example.com', '');
```

## Frontend Preview

![screencapture-localhost-OnlineFood-PHP-2023-02-22-20_44_35](https://user-images.githubusercontent.com/78216965/220661697-31902983-6bcc-4804-864c-37bca11a9cb1.png)

![screencapture-localhost-OnlineFood-PHP-restaurants-php-2023-02-22-20_44_47](https://user-images.githubusercontent.com/78216965/220664145-7817eed5-e56a-464a-b3aa-c81e837dd943.png)

![screencapture-localhost-OnlineFood-PHP-login-php-2023-02-22-20_44_59](https://user-images.githubusercontent.com/78216965/220664347-8cbb77a8-8c64-4b4d-9f86-909286401a9e.png)

![screencapture-localhost-OnlineFood-PHP-registration-php-2023-02-22-20_45_09](https://user-images.githubusercontent.com/78216965/220664419-cc79fae6-e834-426f-9950-93cd3ec77a26.png)

![screencapture-localhost-OnlineFood-PHP-your-orders-php-2023-02-22-20_46_27](https://user-images.githubusercontent.com/78216965/220664502-693d905d-928e-4867-ac70-587f424c5d85.png)

## Backend Preview

![01](https://user-images.githubusercontent.com/78216965/220664885-02d9d951-6249-4fdf-bf14-4c9c6c060725.png)

![02](https://user-images.githubusercontent.com/78216965/220664929-6fcaee2a-a3ad-44cd-8e23-0fd7dd66a990.png)

![03](https://user-images.githubusercontent.com/78216965/220664963-41a8fd30-b6b9-4bb6-8849-51a4983d6c35.png)

![04](https://user-images.githubusercontent.com/78216965/220665094-cf456075-395b-4f1c-97f9-19435e6820bb.png)

![05](https://user-images.githubusercontent.com/78216965/220665181-3d522f74-7b54-4953-9149-5fe0168fc321.png)

![06](https://user-images.githubusercontent.com/78216965/220665234-0156a808-4dc7-47b2-b48e-499ea64912d3.png)

![07](https://user-images.githubusercontent.com/78216965/220665318-818c7bff-ad34-4d6f-95ce-36eb34565047.png)

![08](https://user-images.githubusercontent.com/78216965/220665496-113b0bc2-009d-41a7-a70c-46e4fefc2682.png)
