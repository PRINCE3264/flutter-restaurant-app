# 🍽️ Restaurant Management & Food Ordering System

A feature-rich **Restaurant Management & Food Ordering Application** developed using **Flutter and Firebase**. The application provides a complete digital food ordering experience, enabling customers to explore restaurants, browse menus, manage carts, place orders, make wallet payments, book pickup slots, and track order progress in real time.

It also includes a dedicated Admin Panel for restaurant operations, order management, status updates, and customer notifications.

## 🚀 Key Features

### 🔐 1. Authentication & User Management

- 🔑 Firebase Email & Password Authentication.
- 📱 OTP Verification.
- 👥 Role-Based Access Control (Admin / User).
- 🛡️ Secure Login and Signup.
- 🔄 User Session Management.

### 🛒 2. Customer Features

- 🏪 Browse Restaurants and Vendors.
- 🍔 Explore Food Categories and Menus.
- 🔍 Search and Discover Food Items.
- 🛍️ Add, Update, and Remove Cart Items.
- ❤️ Add Restaurants and Food Items to Favorites.
- 💳 Integrated Wallet Management.
- 📅 Pickup Slot Booking.
- 📦 Place and Manage Food Orders.
- 🚚 Track Order Status in Real Time.
- 🔔 Receive Order and Payment Notifications.
- 🌙 Dark and Light Theme Support.

### 🛠️ 3. Admin Management

- 📊 Admin Dashboard.
- 📋 View and Manage Customer Orders.
- 🏪 Manage Restaurant and Vendor Information.
- 🍽️ Manage Food Items and Menus.
- 🔄 Update Order Status.
- 👥 Monitor Customer Activities.
- 🔔 Trigger Customer Notifications.
- 📈 Monitor Restaurant Operations.

### 🔔 4. Notification Management

Integrated notification system using Firebase Cloud Messaging and Local Notifications.

- 📩 Order Placed Notifications.
- 💰 Payment Success Notifications.
- 📦 Order Status Update Notifications.
- 🔔 Real-Time Push Notifications.
- 📱 Local Device Notifications.
- ⚡ Firebase Cloud Messaging Integration.

### 💳 5. Wallet & Payment Management

- 💰 Wallet Balance Management.
- 💳 Wallet-Based Payments.
- 📜 Transaction History.
- ✅ Payment Success Status.
- 🔔 Payment Notifications.

### 📦 6. Order Management & Tracking

- 🛒 Cart-to-Order Workflow.
- 📋 Order Details and Summary.
- ⏳ Order Processing Status.
- 👨‍🍳 Order Preparation Updates.
- 📦 Order Completion Tracking.
- 📅 Pickup Slot Scheduling.
- 🔔 Real-Time Order Status Notifications.

## 🏗️ Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Cross-Platform UI Development |
| Dart | Application Programming |
| Firebase Authentication | User Authentication |
| Cloud Firestore | Real-Time Database |
| Firebase Cloud Messaging | Push Notifications |
| Provider | State Management |
| Flutter Local Notifications | Device Notifications |

## 🏛️ Application Architecture

The application follows a modular architecture to maintain clean code, reusable components, and better maintainability.

```text
             Flutter Application
                     |
          ┌──────────┴──────────┐
          |                     |
      User Module           Admin Module
          |                     |
          └──────────┬──────────┘
                     |
              Provider Layer
                     |
          ┌──────────┴──────────┐
          |                     |
      Services              Models
          |                     |
          └──────────┬──────────┘
                     |
              Firebase Backend
                     |
       ┌─────────────┼─────────────┐
       |             |             |
 Authentication  Firestore    FCM / Storage
```

## 📂 Project Structure

```text
lib/
│
├── screens/          # Application UI Screens
├── order/            # Order Management Module
├── providers/        # State Management
├── services/         # Firebase & Business Logic
├── models/           # Data Models
├── utils/            # Helper Functions & Constants
│
└── main.dart         # Application Entry Point
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/flutter-restaurant-app.git

cd flutter-restaurant-app
```

### 2. Install Dependencies

```bash
flutter pub get
```

### 3. Configure Firebase

1. Create a Firebase project in the Firebase Console.
2. Register your Flutter application.
3. Enable Firebase Authentication.
4. Configure Cloud Firestore.
5. Enable Firebase Cloud Messaging.
6. Download the required Firebase configuration files.

Place the Android configuration file inside:

```text
android/app/google-services.json
```

For FlutterFire CLI configuration, you can use:

```bash
dart pub global activate flutterfire_cli

flutterfire configure
```

### 4. Run the Application

```bash
flutter run
```

## 📱 Supported Platforms

- ✅ Android
- ✅ Windows
- ✅ Web (Chrome / Edge)

## 🔥 Application Screenshots

The following screenshots demonstrate the application's user interface, food ordering experience, and management features.

### 📱 User Interface & Food Ordering

<img width="420" height="813" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/5faf6092-4d61-47b9-a88a-4b07a081b40d" />

<img width="434" height="844" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/fe281b1e-a30d-404d-aaf1-5235e5806e9a" />

<img width="468" height="842" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/536259ee-4db5-43b8-a2c9-a070bf457f85" />

<img width="444" height="844" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/54146cbd-45d7-4411-ac11-48c13df8f2a9" />

<img width="439" height="848" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/da84959e-e86c-4586-bc1b-cdb4d8530c68" />

<img width="471" height="836" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/88e77af5-ab12-48e0-8b3f-ab14d621b10e" />

<img width="442" height="826" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/9768956c-01c3-4e3b-ac57-798afa337c37" />

<img width="442" height="826" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/f1b1d8a7-cebd-419a-a61b-9b8035b03e48" />

<img width="442" height="837" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/64c8d140-9b42-4497-84e2-071a8d2b33f7" />

<img width="448" height="839" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/8992f016-1fc8-4eab-b58f-483cb03deab4" />

<img width="442" height="840" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/d72f9d40-55b3-4cbc-b68f-0b19aa82adf0" />

<img width="430" height="839" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/34078cdd-270a-488b-a0df-41c4f76431c0" />

<img width="420" height="836" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/b1f3bbc7-f74c-42f2-83db-6b38612f0877" />

<img width="437" height="846" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/9d75ac42-b1a1-4f1a-baf1-eb29f0a2f05d" />

<img width="412" height="821" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/20f07725-b656-4501-909c-81580eac509f" />

<img width="412" height="821" alt="Restaurant App Screenshot" src="https://github.com/user-attachments/assets/ed4ea0b1-0c61-4f0e-bc44-e8465f35b58d" />

## 🔮 Future Enhancements

- 💳 Third-Party Payment Gateway Integration.
- 🗺️ Live Delivery Tracking with Google Maps.
- 📊 Advanced Sales and Order Analytics.
- 🌐 Dedicated Admin Web Dashboard.
- ⭐ Customer Reviews and Ratings.
- 🎟️ Discount Coupons and Promotional Offers.
- 📈 Restaurant Performance Reports.

## 👨‍💻 Developer

**Prince Vidyarthi**

Flutter Developer | Software Developer

## 🏁 Project Highlights

- Complete Food Ordering Workflow.
- Firebase-Powered Backend Integration.
- Role-Based User and Admin Modules.
- Real-Time Order and Notification Management.
- Modular Flutter Application Architecture.

---

⭐ **If you find this project useful, consider giving it a star on GitHub!**

**Built with ❤️ using Flutter & Firebase**
