# 🎓 Student Fee Notification System

## 📖 Description

The Student Fee Notification System is a Python-based project that automates fee reminder notifications for students through email. The application stores student information using Python dictionaries and provides various operations to manage student records and fee details efficiently.

The project also includes OTP generation for verification and email notification functionality using Python modules.

---

## 🚀 Features

- Add student details
- Store student information using dictionaries
- Generate OTP for verification
- Send fee reminder notifications through email
- View student records
- Update student fee details
- Delete student records
- Manage fee status effectively

---

## 🛠️ Technologies Used

- Python
- Dictionary Data Structure
- SMTP (Email Service)
- Random Module (OTP Generation)
- Python Built-in Modules

---

## 📂 Project Structure

```bash
Student-Fee-Notification-System/
│
├── main.py
├── otp_generator.py
├── email_notification.py
├── student_management.py
├── README.md
```

---

## ⚙️ Working Process

1. Enter student details.
2. Store details in a Python dictionary.
3. Generate OTP for verification.
4. Manage student fee information.
5. Send fee reminder emails automatically.
6. Update or delete student records when required.

---

## 📊 Student Data Format

```python
students = {
    101: {
        "name": "John",
        "email": "john@example.com",
        "fees": 5000
    },
    102: {
        "name": "David",
        "email": "david@example.com",
        "fees": 3000
    }
}
```

---

## 🔐 OTP Generation

The system generates a random OTP for verification purposes.

Example:

```text
Generated OTP: 483921
```

---

## 📧 Email Notification

The project uses Python's SMTP library to send fee reminder emails to students.

Sample Email Message:

```text
Subject: Fee Reminder

Dear Student,

Your pending fee amount is ₹5000.
Please pay the fee before the due date.

Thank You.
```

---

## ▶️ How to Run

### Clone the Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

### Navigate to Project Folder

```bash
cd your-repository-name
```

### Run the Program

```bash
python main.py
```

---

## 📌 Operations Available

- Add Student
- View Student
- Update Student Details
- Delete Student
- Generate OTP
- Send Fee Notification Email
- Exit

---

## 🎯 Learning Objectives

This project demonstrates:

- Python Programming Fundamentals
- Dictionary Data Structures
- CRUD Operations
- Email Automation
- OTP Generation
- Data Management Techniques

---

## 📸 Sample Output

```text
===== Student Fee Notification System =====

1. Add Student
2. View Student
3. Update Student
4. Delete Student
5. Generate OTP
6. Send Fee Notification
7. Exit

Enter your choice: 6

Email Notification Sent Successfully!
```

---

## 👨‍💻 Author

Your Name

---

## 📄 License

This project is created for educational and learning purposes.
