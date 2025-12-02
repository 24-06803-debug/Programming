# EcoPoints System

EcoPoints Systemn is a Java console-based application that allows users to deposit recyclable items and earn points, which can then be converted into peso value.
The project demonstrates the core of Object-Oriented Programming (OOP) including Abstraction, Inheritance, Encapsulation, and Polymorphism.

---

## 🧩Features 

### ✔️Recyclable Items Type (OOP - Abstraction & Inheritance)
The system contains an abtract class 'RecyclableItem' and three subclasses:
- **PlasticBottle**
- **AluminumCan**
- **PaperProduct**

Each Item:
- Stores the number of pieces 
- Calculate point based on a base rule:
  **Every 3 pieces = 1 point**
- Has custom multipliers depending on material type

## 👥User (Encapsulation)

The 'User' class stores:
= Username
- Email
- Password
- Age
- Gender
- Total points earned

Methods allow updating and retriving user information while fields private.

---

## 💼Transaction System

When a user deposits items, a 'Transaction' object is created containing:
- User preference
- Deposited recyclable items
- Total points earned
- Peso conversion (₱0.25 per point)
- Delivery details
- Date & Time
- Delivery fee

The transaction:
- Calculate total points
- Converts points into peso value
- Updates the user's total points

---

## 🧮Peso Converts
1 point = ₱0.25

## Running the program

**Compile the Program**

  Type:
 
    java EcopointsSystem.java

**Run the Program**

  Type:
 
    java EcoPointsSystem

## Sample Output
Go Green, Get Points! Recycle with Eco-Points and GreenPath.

Enter (L) to Login, (S) to Signup, or (E) to Exit: S

1. Enter Username: Hannah Faith
2. Enter Email: hannahfaith.12@gmail.com
3. Create Password: 101204
4. Enter Age: 21
5. Enter Gender (M/F/Other): F
   
Signup Successfully!

Categorized 1 point - 0.25 pesos
Choose a category (points):
1. Plastic Bottles (1.0)
2. Aluminum Cans (1.5)
3. Paper Products (0.5)
4. Glass Bottles (2.0)
5. Plastic Products (0.8)
6. Cardboard (0.7)
7. E-Waste (5.0)
8. DONE SELECTING ITEMS
Enter Choices: 7
How many pieces? 2

Choose a category (points):
1. Plastic Bottles (1.0)
2. Aluminum Cans (1.5)
3. Paper Products (0.5)
4. Glass Bottles (2.0)
5. Plastic Products (0.8)
6. Cardboard (0.7)
7. E-Waste (5.0)
8. DONE SELECTING ITEMS
Enter Choices: 5
How many pieces? 12

Choose a category (points):
1. Plastic Bottles (1.0)
2. Aluminum Cans (1.5)
3. Paper Products (0.5)
4. Glass Bottles (2.0)
5. Plastic Products (0.8)
6. Cardboard (0.7)
7. E-Waste (5.0)
8. DONE SELECTING ITEMS
Enter Choices: 8

Select delivery method (P=Pickup, D=Self-Delivery): D
Enter Date & Time (e.g. 12-03-25 10:00 AM): 12-05-25 1:00 AM

TRANSACTION DETAILS
1. Recycler: Hannah Faith
2. Points Earned: 3
3. Equivalent Peso: 0.75 PHP
4. Method: Self-Delivery
5. Company Address: GreenPath Recycling Center, Main St. 123
6. Date & Time: 12-06-25 1:00 AM
7. Items:
 - E-Waste (2 pieces)
 - Plastic Product (12 pieces)

Your Total Points: 3
Peso Equivalent: 0.75 PHP

Thank you for recycling with GreenPath!

## Author

**Authors**
- Hannah Faith Parane
- Sofia Gabrielle Maniebo
- Rio Ann Kim Masalunga
