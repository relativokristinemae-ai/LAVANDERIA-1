### Laundry Service Management Application

**Making laundry transactions simpler, faster, and more organized.**

Lavanderia is a mobile application developed using **Flutter and Dart** for customers and laundry shop personnel. It helps customers select laundry services, enter their laundry weight, view the estimated cost, place orders, and monitor order progress. It also provides laundry staff with a simple way to view customer orders and update their statuses.

The name **Lavanderia** is inspired by *lavare*, a Latin word meaning “to wash.”

---

## 📱 Overview

Lavanderia is designed to organize basic laundry shop transactions in one mobile application. Instead of relying entirely on handwritten records and manual calculations, customers can submit their laundry details through the app while staff can manage submitted orders in an organized dashboard.

The application has two main user roles:

- **Customer** — selects a laundry service, enters the laundry weight, checks the estimated price, confirms an order, and tracks its status.
- **Admin / Laundry Staff** — views customer orders, checks order details, updates laundry statuses, and marks completed orders as claimed.

Lavanderia focuses on the essential functions of a laundry shop and provides a straightforward interface that is easy to understand and navigate.

## ✨ Core Features

### 1. Customer Account and Access
- Welcome screen displaying the Lavanderia name and application introduction.
- Login and registration screens for accessing or creating an account.
- Separate customer and admin access based on the assigned user role.

### 2. Home Dashboard
- Displays the main application interface and available laundry services.
- Provides navigation to the laundry service selection and customer orders.
- Gives customers a convenient starting point for placing and monitoring orders.

### 3. Laundry Service Selection
Customers can choose from the available laundry services:

- **Wash and Fold**
- **Wash, Dry, and Fold**
- **Ironing Service**
- **Dry Cleaning** (optional)

The selected service is included in the customer's order details.

### 4. Laundry Price Calculator
Customers enter the weight of their laundry in kilograms. The application calculates the estimated total cost based on the selected service's price per kilogram.

**Sample calculation:**

| Detail | Example |
|---|---:|
| Laundry weight | 5 kg |
| Price per kilogram | ₱35 |
| Estimated total | **₱175** |

Formula:

`Total Price = Laundry Weight × Price per Kilogram`

The displayed amount is an estimate based on the information entered in the application.

### 5. Order Confirmation and Summary
Before submitting an order, customers can review the transaction details, including:

- Customer name
- Selected laundry service
- Laundry weight
- Price per kilogram
- Estimated total amount
- Order date

This allows customers to check their information before confirming the order.

### 6. My Orders and Laundry Tracking
Customers can view their submitted orders and monitor their progress.

**Order statuses:**

| Status | Description |
|---|---|
| Pending | The order has been submitted and is awaiting processing. |
| Washing | The laundry is currently being washed. |
| Drying | The laundry is undergoing the drying process. |
| Ready for Pickup | The laundry is ready to be collected. |
| Claimed | The customer has claimed the completed laundry. |

The order status is updated by the laundry staff.

### 7. Admin Dashboard and Order Management
The admin dashboard allows laundry staff to:

- View customer orders.
- Select and inspect an order.
- Check customer and laundry details.
- Review the estimated total amount.
- Update the laundry order status.
- Mark completed orders as claimed.
- View orders with their updated statuses.

This feature helps staff organize transactions and monitor the progress of each laundry order.

---

## 🔄 Application Workflow

Lavanderia has two main workflows: Customer Flow and Admin Flow.

### Customer Flow

1. Start the application.
2. Open Lavanderia.
3. Log in or register.
4. Go to the Home Screen.
5. Select a laundry service.
6. Enter the laundry weight in kilograms.
7. View the calculated total price.
8. Review and confirm the order.
9. Submit the laundry order.
10. Track the order status.
11. Claim the laundry when it is ready.
12. End.

### Admin Flow

1. Start the application.
2. Open the Admin Dashboard.
3. View customer orders.
4. Select an order.
5. Check the order details.
6. Update the laundry status.
7. Mark the order as claimed when collected.
8. View the updated orders.
9. End.

---

## 🖥️ Proposed Application Screens

| Screen | Description |
|---|---|
| Welcome Screen | Displays the application name, logo, and introduction. |
| Login and Registration | Allows users to log in or create an account. |
| Home Screen | Displays available laundry services and navigation options. |
| Laundry Services | Allows customers to select a laundry service. |
| Price Calculator | Accepts laundry weight and calculates the estimated cost. |
| Order Confirmation | Shows the order details and estimated total before submission. |
| My Orders | Displays the customer's submitted orders and their statuses. |
| Order Tracking | Shows the progress of an order from Pending to Claimed. |
| Admin Dashboard | Allows staff to view and manage customer orders. |
| Order Details | Displays customer information, selected service, laundry weight, and total amount. |

---

## 🎨 UI Design and User Experience

Lavanderia aims for a clean, simple, and organized interface suitable for both customers and laundry shop staff.

**Design priorities:**
- Simple navigation and clearly labeled buttons.
- Organized order cards and transaction details.
- Readable price and laundry weight information.
- Clearly visible order status labels.
- Consistent colors, typography, spacing, and screen layouts.
- Easy-to-understand forms with input validation.

The interface should help users complete common laundry transactions without unnecessary steps.

## 🛠️ Development Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Flutter | Main framework for developing the mobile application. |
| Dart | Programming language used to implement the application's features. |
| Visual Studio Code | Code editor for writing and managing the source code. |
| Android Studio | Android SDK configuration and emulator setup. |
| Android Emulator / Physical Device | Used to run and test the application. |
| Figma (Optional) | Used for planning and designing the user interface. |
| Local Storage | Used to store application data and laundry order records, depending on the final implementation. |
| GitHub (Optional) | Used for source code backup and version control. |

## 📂 Suggested Project Structure

The following is a suggested organization for the Flutter source code. The actual folder names may vary depending on the final implementation.

```text
lavanderia/
├── android/
├── assets/
│   ├── images/
│   └── icons/
├── lib/
│   ├── main.dart
│   ├── models/
│   │   └── laundry_order.dart
│   ├── screens/
│   │   ├── welcome_screen.dart
│   │   ├── login_screen.dart
│   │   ├── register_screen.dart
│   │   ├── home_screen.dart
│   │   ├── services_screen.dart
│   │   ├── price_calculator_screen.dart
│   │   ├── order_confirmation_screen.dart
│   │   ├── my_orders_screen.dart
│   │   ├── order_tracking_screen.dart
│   │   └── admin_dashboard_screen.dart
│   ├── widgets/
│   ├── services/
│   └── utils/
├── test/
├── pubspec.yaml
└── README.md
```

## 🗄️ Order Information and Data Management

Each laundry order should contain the information needed to process and monitor the transaction:

| Order Information | Description |
|---|---|
| Customer Name | Name of the person placing the order. |
| Selected Service | Laundry service chosen by the customer. |
| Laundry Weight | Weight entered in kilograms. |
| Price per Kilogram | Rate used for the selected service. |
| Total Amount | Estimated cost based on weight and rate. |
| Order Date | Date the order was submitted. |
| Order Status | Current progress of the laundry order. |

Order information is used by the customer to review and track transactions and by staff to manage the laundry process.

## 🧪 Testing and Quality Assurance

The application should be tested to check whether its main features work correctly and whether users can complete the expected workflows.

**Suggested testing areas:**

- Login and registration input validation.
- Laundry service selection.
- Validation of laundry weight input.
- Correct price calculation based on the entered weight and service rate.
- Display of complete order summaries.
- Successful order submission.
- Customer access to submitted orders.
- Admin access to customer orders.
- Correct order status updates.
- Correct display of the Ready for Pickup and Claimed statuses.
- Navigation between customer and admin screens.

## 🎬 Suggested Live Demo Walkthrough

1. **Welcome and Login** — Open Lavanderia and demonstrate the login or registration interface.
2. **Customer Home Screen** — Show the main dashboard and available laundry services.
3. **Service Selection** — Select a laundry service.
4. **Price Calculation** — Enter a sample laundry weight and demonstrate the automatic calculation.
5. **Order Confirmation** — Review the order summary and submit the order.
6. **My Orders and Tracking** — Show the submitted order and its current status.
7. **Admin Dashboard** — Open the admin side and display the customer orders.
8. **Order Management** — Select an order and update its laundry status.
9. **Claimed Order** — Demonstrate how an order is marked as claimed after collection.

## 📌 Project Scope and Limitations

### Scope

Lavanderia focuses on basic laundry service and transaction management. Its main functions include:

1. Customer registration and order placement.
2. Selection of available laundry services.
3. Laundry weight input and automatic price calculation.
4. Display of order summaries and transaction details.
5. Monitoring of laundry order statuses.
6. Admin management of customer orders and status updates.

### Limitations

1. Laundry weight is manually entered based on the actual measurement from a physical weighing scale.
2. The application calculates only the estimated laundry service cost based on the selected service and weight.
3. Online payments and payment gateway integration are not included.
4. Laundry staff manually update the status of each order.
5. Home delivery and pickup scheduling are not included in the initial version.
6. The application focuses on basic laundry shop operations rather than advanced business management features.

## 🔮 Possible Future Enhancements

The following features may be considered for future versions, subject to the project's requirements:

- Digital receipts and printable order summaries.
- Daily and monthly transaction reports.
- More detailed laundry service and pricing management.
- Customer notifications when an order is ready for pickup.
- Order history and search filters.
- Improved data backup and synchronization.

## 👥 Project Members

| Member | Role |
|---|---|
| **Aytona, Kimberlyn C.** | UI/UX Designer / Project Manager / Documentation |
| **Relativo, Kristine Mae R.** | Lead Developer / Flutter Developer / Testing and Quality Assurance |

---

**LAVANDERIA — Making laundry transactions easier, one load at a time.**

*IT 331 – Application Development and Emerging Technologies*  
*Computer Science Department*  
*1st Semester, AY 2026–2027*
