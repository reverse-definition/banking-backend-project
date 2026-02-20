Backend Banking System
Author: Abubakar I Bidari
Date: 20-02-2026
________________________________________
PROJECT OVERVIEW
This project is a simple backend banking system implemented in Python.
It models core banking operations such as deposits, withdrawals, balance enquiry, and overdraft handling.
The goal of this project is to demonstrate clean object-oriented design, proper validation logic, and extendable account architecture that can later be integrated into a REST API or database-backed system.
This project is intentionally minimal and readable.
________________________________________
FEATURES
1.	Account (Base Class)
o	Deposit money with validation
o	Withdraw money with balance checks
o	Check current balance
o	Standardized transaction output
2.	SavingsAccount
o	Inherits from Account
o	Designed for future extension (interest, withdrawal limits, etc.)
3.	CurrentAccount
o	Inherits from Account
o	Supports configurable overdraft limit
o	Allows balance to go negative up to the defined limit
o	Displays overdraft usage and remaining limit
________________________________________
TECH STACK
•	Python 3.8+
•	Jupyter Notebook (optional)
•	No external libraries required
________________________________________
HOW TO RUN
Option 1: Using Notebook
1.	Install Jupyter (if not already installed)
2.	Open backend-banking-system.ipynb
3.	Run the three class cells
4.	Create account objects and test operations
Option 2: As a Python script
1.	Export classes into a Python file (e.g., account.py)
2.	Create a demo.py file
3.	Run:
python demo.py
________________________________________
EXAMPLE USAGE
from account import Account, SavingsAccount, CurrentAccount
acc = Account("Abu", "A1001", 1000)
acc.deposit(200)
acc.withdraw(100)
acc.check_balance()
cur = CurrentAccount("Abu", "C2001", 0, overdraft_limit=300)
cur.withdraw(250)
cur.check_overdraft_limit()
________________________________________
DESIGN NOTES
•	Transaction reporting is handled by a private helper method for consistent output.
•	Methods return True or False to allow programmatic testing.
•	Overdraft limit is enforced by computing the lowest allowed negative balance.
•	Clear validation ensures negative or invalid transactions are rejected.
________________________________________
LIMITATIONS
This is a learning and demonstration project.
It does NOT include:
•	Database persistence
•	Authentication or authorization
•	Encryption
•	Logging framework
•	Regulatory compliance
•	Production-grade error handling
It should not be used in real financial systems.
________________________________________
POSSIBLE FUTURE IMPROVEMENTS
•	Add database persistence (SQLite / PostgreSQL)
•	Add REST API layer (FastAPI or Flask)
•	Implement structured transaction records instead of print-based output
•	Add automated unit tests using pytest
•	Add CI pipeline using GitHub Actions
•	Implement interest calculation for SavingsAccount
•	Add transaction history tracking
________________________________________
PROJECT PURPOSE
This project demonstrates:
•	Object-oriented design in Python
•	Inheritance and method overriding
•	Input validation and defensive programming
•	Clean separation of concerns
It serves as a foundational backend logic model that can be expanded into a full financial application.
