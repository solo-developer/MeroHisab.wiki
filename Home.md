📘 Basic Version – Product Specification (V1)
🧾 Overview

This document describes the Basic Version (V1) of the Mero Hisab mobile application.
It outlines why the app exists, what it includes, and how it works—using simple accounting terms suitable for everyday users.

🎯 1. Purpose (Why)

Most people struggle to track income, expenses, and cash/bank balances. Traditional accounting apps feel too complicated.

The goal of the Basic Version is to provide:

A simple daily-use money tracker

Clean design, everyday language

Reliable reports and statements

Offline-first usage

Suitable for individuals, students, small shops, freelancers

This version avoids complex accounting (like journal entries, petty cash books, discount ledgers, depreciation, etc.) and focuses on simplicity + usefulness.

🧩 2. Scope (What)

The Basic Version includes everything needed for personal finance tracking:

✔ Core Modules

Income Entry

Expense Entry

Multiple Wallets (Cash/Bank/Digital Wallets)

Categories & Subcategories

Dashboard Overview

Transaction History & Filters

Monthly Summary Report

Account Statement

Backup & Restore (Local)

Multi-language Support

Offline-first Architecture

Settings (Categories/Wallets/Language/Data Export)

🛠 3. Features (Detailed)
### 3.1 Income & Expense Tracking

Money In / Money Out toggle

Fields:

Amount

Category

Wallet (Cash, Bank, Digital)

Date & Time

Notes

Simple interface suitable for all users

### 3.2 Wallet Management

Default wallets:

Cash

Bank

Digital Wallet (eSewa/Khalti etc.)

Add/Edit/Delete custom wallets

Wallet balance auto-calculated based on transactions

### 3.3 Categories

Pre-loaded categories:

Food

Transport

Salary

Utilities

Shopping

Education

Business

Health

Miscellaneous

User can add custom categories

Category icons included for visual clarity

### 3.4 Dashboard

Shows:

Today’s Income

Today’s Expense

Monthly Income & Expense

Net Savings

Total Wallet Balance

Recent 5 transactions

### 3.5 Transaction History

Full list of all transactions

Filter by:

Date range

Category

Wallet

Income / Expense

### 3.6 Monthly Summary

Total income

Total expense

Net savings

Category breakdown

Optional charts (bar, pie)

### 3.7 Account Statement

Format includes:

Date

Transaction Type (Income/Expense)

Category

Wallet

Amount

Notes

Export Options:

PDF

Excel (optional)

### 3.8 Backup & Restore

Local phone storage backup

Restore from file

Future versions: cloud backup (Pro)

### 3.9 Multi-language Support

English

Nepali

Uses simple everyday language, e.g.:

"Money In" instead of "Debit"

"Money Out" instead of "Credit"

"Wallet" instead of "Ledger"

### 3.10 Offline Support

Full offline functionality

Local SQLite storage

Smooth performance even with 10,000+ records

### 3.11 Settings Page

Contains:

Category management

Wallet management

Language selection

Export data

Backup/restore

App info

🏗 4. Technical Overview (How)
Platform

Android App (Kotlin/Flutter/React Native)

iOS optional in later updates

Database

SQLite (local storage)

Suitable for offline-first personal finance app

Architecture

MVVM or Clean Architecture

Repository pattern

Local caching of computed data (dashboard numbers, charts)

🧪 5. Testing Requirements
Functional Tests

Add/edit/delete income

Add/edit/delete expense

Wallet balance auto-updating

Backup & restore flow

Language switching

Performance Tests

Large database (10k+ records)

Fast filtering

Fast dashboard loading

Usability Tests

App must be usable by non-technical users

All terms must remain simple

🚀 6. Future Upgrade Path (For Paid/Pro Version)

The Basic Version prepares ground for future enterprise-level features:

Petty cash

Party accounts

Ledger reports

Profit/Loss

Stock management

Cloud sync

Multi-device support

Team/employee access

Discounts, dues, credit sales

Invoice generation

📄 7. Versioning

V1 (Basic Version) includes only the simple features listed above.
Enhanced versions (V2/V3/Pro) will build on this foundation.

🏁 8. Conclusion

This Basic Version is designed to be simple, fast, and user-friendly—ideal for personal finance tracking. It uses common language and focuses on essential money tracking features without overwhelming users.