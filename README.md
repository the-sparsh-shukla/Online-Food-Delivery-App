# 🍔 Online Food Delivery App

A Java backend-style console application that simulates core food delivery order processing using clean Object-Oriented Programming (OOP) principles.

This project is designed as a mini backend system for learning and demonstrating real-world Java concepts such as abstraction, inheritance, polymorphism, encapsulation, and service-layer-driven design.

---

## 📌 Features

- ✅ Abstract `Order` base class with shared order fields and behavior
- ✅ Multiple order types:
  - `RegularOrder` (no discount)
  - `PremiumOrder` (20% discount)
- ✅ Static delivery charge shared across all orders (`40`)
- ✅ Food item management with categories using enums
- ✅ Order status lifecycle tracking using enum-based states
- ✅ Service layer (`OrderService`) for backend business logic
- ✅ Add/remove items from orders
- ✅ Dynamic base amount calculation from items
- ✅ Coupon support (`FLAT50`, `SAVE10`)
- ✅ Tax calculation (`5%`)
- ✅ Bill calculation through runtime polymorphism
- ✅ Total revenue calculation across all orders
- ✅ Filter/view orders by type
- ✅ Menu-driven interactive console simulation

---

## 🛠️ Technologies Used

- **Language:** Java (JDK 8+ recommended, JDK 11+ preferred)
- **Architecture Style:** Console-based backend simulation
- **Paradigm:** Object-Oriented Programming (OOP)
- **Build/Run:** `javac` and `java` (no external dependencies)

---

## 📂 Project Structure

```text
Online-Food-Delivery-App/
├── src/
│   └── com/
│       └── fooddelivery/
│           ├── app/
│           │   └── OnlineFoodDeliveryApp.java
│           ├── model/
│           │   ├── FoodCategory.java
│           │   ├── FoodItem.java
│           │   ├── Order.java
│           │   ├── OrderStatus.java
│           │   ├── PremiumOrder.java
│           │   └── RegularOrder.java
│           └── service/
│               └── OrderService.java
├── out/                         # Compiled .class files (generated)
└── README.md
```

---

## 🧠 OOP Concepts Demonstrated

- **Inheritance**
  - `RegularOrder` and `PremiumOrder` inherit from `Order`.

- **Abstract Class**
  - `Order` is abstract and enforces bill calculation behavior.

- **Method Overriding**
  - Subclasses implement their own bill logic (`calculateBill()`).

- **Runtime Polymorphism**
  - Orders are stored in `List<Order>` and billed dynamically.

- **Encapsulation**
  - Private fields with controlled access via getters/setters.

- **Static Variable**
  - Shared `DELIVERY_CHARGE` across all orders.

- **Enum Usage**
  - `FoodCategory` and `OrderStatus` for strongly typed constants.

- **Service Layer Pattern**
  - `OrderService` contains business logic separate from UI/menu flow.

---

## ▶️ How to Run in VS Code

### 1) Prerequisites

- Install **JDK 8+** (JDK 11+ recommended)
- Install **VS Code**
- Install **Extension Pack for Java** (recommended)

### 2) Open Project

- Open folder: `Online-Food-Delivery-App` in VS Code

### 3) Compile

Run in terminal from project root:

```bash
javac -d out src/com/fooddelivery/model/*.java src/com/fooddelivery/service/*.java src/com/fooddelivery/app/*.java
```

### 4) Execute

```bash
java -cp out com.fooddelivery.app.OnlineFoodDeliveryApp
```

### 5) Use Menu Options

Use numeric options in console to:

1. Create Regular Order
2. Create Premium Order
3. Add food items
4. Remove items
5. Apply coupon
6. View all orders
7. Calculate bills (polymorphism demo)
8. Update order status
9. Exit

---

## 🖥️ Sample Console Output

```text
========== ONLINE FOOD DELIVERY APP ==========
1. Create Regular Order
2. Create Premium Order
3. Add food items
4. Remove items
5. Apply coupon
6. View all orders
7. Calculate bills (polymorphism demo)
8. Update order status
9. Exit
==============================================
Choose option: 1
Regular order created with ID: 1001

Choose option: 3
Available Orders:
- ID: 1001 | Type: RegularOrder
Enter orderId: 1001
Enter item name: Paneer Tikka
Enter item price: 250
Select category:
1. STARTER
2. MAIN_COURSE
3. BEVERAGE
4. DESSERT
5. FAST_FOOD
Enter choice: 1
Item added successfully.

Choose option: 5
Enter coupon code (FLAT50 / SAVE10): FLAT50
Coupon applied.

Choose option: 7
===== PROCESSING ALL ORDERS (POLYMORPHISM) =====
Order 1001 [RegularOrder] -> Final Bill: 252.50
Total Revenue: 252.50
===============================================
```

---

## 🚀 Future Improvements

- Add persistent storage (MySQL/PostgreSQL)
- Introduce repository and DAO layers
- Add user/customer and restaurant modules
- Integrate payment gateway simulation
- Add logging framework (`SLF4J` + `Logback`)
- Expose REST APIs using Spring Boot
- Add unit and integration tests (JUnit + Mockito)
- Add role-based access (Admin, Customer, Delivery Partner)

---

## 👤 Author

**SPARSH SHUKLA**  
Java Backend Developer

---

## 📄 License

This project is licensed under the **MIT License**.  
You may use, modify, and distribute it for learning and educational purposes.

