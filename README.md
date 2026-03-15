Simple Payment Application
A lightweight, terminal-based Digital Wallet built with Python. This application demonstrates the core principles of Object-Oriented Programming (OOP) by managing a user's financial balance through a structured class interface.

 Features
Top-up Balance: Add funds to your account instantly.

Make Payments: Deduct costs from your balance with built-in validation to prevent overdrafts.

Real-time Balance Check: View your current standing at any time.

Interactive CLI: A simple, loop-based menu for a seamless user experience.

 Technical Breakdown
 
The project is centered around the PaymentApp class, which encapsulates the financial logic:

__init__: Sets the starting balance to 0.

add_money(amount): Increases the balance and confirms the new total.

make_payment(amount): Checks if the user has sufficient funds before deducting the amount; otherwise, it triggers an "Insufficient Balance" warning.

view_balance(): A quick getter method to display the current state of the wallet.

 Getting Started

 Prerequisites
Python 3.x

Installation & Usage
Clone the repository:

Bash
git clone https://github.com/your-username/payment-app-python.git
Run the script:

Bash
python main.py


Usage Example
Plaintext
--- Payment App Menu ---
1. Add Money
2. Make Payment
3. View Balance
4. Exit

Choose an option: 1
Enter amount to add: 50
Added $50.0. New Balance: $50.0
