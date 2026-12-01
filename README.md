#### Python Bank & ATM System (v3)

An object-oriented banking and ATM simulation built in Python with persistent JSON storage and graceful error handling. 

#### What's New in v3

* **Refactored Customer Lookup (find_customer):** Removed repeated loops across Bank methods by centralizing PIN lookup and data retrieval into a single helper method.
* **Graceful Error Handling:** Bank raises ValueError for invalid amounts or insufficient funds, while ATM catches them with try / except blocks to display clear user messages without crashing.
* **Clean Entry Point:** Wrapped demo transactions in if __name__ == '__main__': so the classes can be safely imported into other scripts.

#### Core Features (v2 & v3)

* **JSON Database Persistence:** Balances and transaction histories save automatically to accounts.json between runs.
* **Multi-User Support:** Supports multiple customer accounts, each authenticated by their own 4-digit PIN.
* **Object-Oriented Composition:** Separates responsibilities across four dedicated classes.

#### Project Structure

* bank.py — Contains the core classes and demo script: 

  * **BankDatabase**: Handles loading from and saving to accounts.json.
  * **Bank**: Manages core banking logic (find_customer, withdraw, deposit, check_balance, info, and transaction_history).
  * **DebitCard**: Connects to Bank via composition to process card payments.
  * **ATM**: Provides the customer-facing interface and catches transaction errors gracefully.
* accounts.json — Stores customer profiles, PINs, account numbers, wallet balances, and transaction logs.

#### How to Run

1. Make sure bank.py and accounts.json are in the same folder.
2. Run the script: 

bash

python bank.py

Use code with caution.

Copy code text to clipboard.
