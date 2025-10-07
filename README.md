🏦 Banking Management System

📖 Overview

The Banking Management System is a Java-based console application that allows users to perform basic banking operations such as creating accounts, depositing money, withdrawing funds, checking balances, and more.
It uses JDBC (Java Database Connectivity) to connect and interact with a MySQL database for storing user and transaction details securely.


🧠 Key Features

🧾 Create a new bank account

💰 Deposit and withdraw money

📊 Check account balance

🔐 Secure account access using a 4-digit PIN

🗑️ Delete or update account details

🧩 MySQL integration via JDBC




⚙️ Technologies Used
Component	Technology
Programming Language	Java (Core Java + JDBC)
Database	MySQL
IDE	Eclipse / IntelliJ IDEA
JDBC Driver	MySQL Connector/J
Version Control	Git & GitHub


🗃️ Database Structure

Database Name: BankingSystem
Table: accounts

CREATE TABLE accounts (
    account_number BIGINT NOT NULL PRIMARY KEY,
    full_name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    balance DECIMAL(10,2) NOT NULL,
    security_pin CHAR(4) NOT NULL
);
