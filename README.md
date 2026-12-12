# Bakery Production Queue
CS212 – Data Structures | Team 95 | Section 7237

## Description
Console application (C++) managing a bakery's production workflow:
- Linked List → Recipes
- Queue → Orders waiting for ovens (FIFO)
- Stack → Finished batches (LIFO)
- BST → Order lookup by ID

## Requirements
- C++ compiler with C++11 or later (g++ / MinGW / MSVC)
- No external libraries

## How to Compile and Run

### Using g++ (Windows / Linux / macOS)
```bash
cd Source_Code
g++ BakeryProductionQueue.cpp -o bakery
./bakery          # Linux / macOS
bakery.exe        # Windows
```

### Using Visual Studio
1. Create a new Empty C++ Console project.
2. Add `Source_Code/BakeryProductionQueue.cpp` to Source Files.
3. Press Ctrl+F5.

## Sample Workflow
1. Option 1: add a recipe (e.g., ID 101, Chocolate Cake)
2. Option 5: add an order for that recipe
3. Option 11: process the next order (Queue → Stack)
4. Option 13: display finished batches

## Project Structure
- `Source_Code/` – source code
- `Report/` – project report
- `Screenshots/` – execution screenshots
- `Tests/` – test cases

## Team Members
| Name | ID |
|------|----|
| Mustafa Gomaa Abdul-Fattah Gomaa | 200071882 |
| Ziad Tawfik Saeed Tawfik | 200069205 |
| Muhammad Ahmed Muhammad Ali | 200085531 |
| Sakaw Mohamed Abdien Mohamed | 200067208 |
| Yusuf Ziauddin Kamal Yusuf | 200084038 |
| Mohamed Adel Abdel Al-Hamid Abou | 200074941 |
