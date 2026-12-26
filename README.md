# Library Inventory Management System

A modular, menu-driven library inventory system written in C. It manages books and products, stock levels, categories and suppliers, library users and borrowing transactions, with records saved to text files between runs.

Built as a five-person group project at Asia Pacific University, where I led the team. Each team member owned one module ("role").

## Features

| Module | What it does |
|--------|--------------|
| Product management | Add, view, update and delete products, held in a linked list |
| Inventory and stock | Add and remove books, update stock, low-stock alerts, inventory report |
| Categories and suppliers | Add, view, update and delete categories and suppliers |
| Users and transactions | Manage library users and borrowing transactions with linked lists |
| File operations and reports | Generic add, read, update and delete on the data files |

## Tech stack

- C (C99), standard library only
- Linked lists and dynamic memory (`malloc` / `free`)
- Header files per module for a clean, modular design
- Text-file storage

## Getting started

### With GCC

```bash
git clone https://github.com/CrypticWHO/Library-System.git
cd Library-System/LibraryCoreInventory
gcc -o library main_menu.c product.c library_inventory.c category_and_supplier.c user_transaction.c file_operations.c
./library
```

On Windows, run `library.exe` instead of `./library`.

### With Code::Blocks

Open `LibraryCoreInventory/LibraryCoreInventory.cbp` and press **Build and run**.

## Project structure

```
LibraryCoreInventory/
├── main_menu.c                  # Entry point and main menu
├── product.c / .h               # Product management
├── library_inventory.c / .h     # Inventory and stock
├── category_and_supplier.c / .h # Categories and suppliers
├── user_transaction.c / .h      # Users and transactions
├── file_operations.c / .h       # File operations and reports
└── *.txt                        # Data files (sample data included)
```
