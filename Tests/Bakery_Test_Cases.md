# Bakery Production Queue — Testing Table

**Project:** #95 Bakery Production Queue (CS212 – Data Structures)
**Structure mapping:** Linked List → Recipes | Queue → Orders awaiting ovens | Stack → Finished batches | BST → Order lookup by ID

> This table covers only the tests shown in the execution screenshots (Screenshots 1–20).

| ID | Screenshot | Menu Choice | Test Input | Expected Output | Actual Output | Outcome |
|----|-----------|-------------|-----------|-----------------|---------------|---------|
| T1 | 1 | — | Run the program | Main menu with all operations (1–19, 0) and input prompt | Main menu displayed with Recipe, Order, Queue, Stack, BST and System sections | Pass |
| T2 | 2 | 1 | Recipe ID `101`, Name `Chocolate Cake`, Ingredients `Chocolate, Milk, Flour`, Time `45` | Recipe is added | `Recipe added successfully!` | Pass |
| T3 | 3 | 1 | Recipe ID `102`, Name `Vanilla Cake`, Ingredients `Vanilla, Milk, Flour`, Time `35` | Recipe is added | `Recipe added successfully!` | Pass |
| T4 | 4 | 1 | Recipe ID `103`, Name `croissant`, Ingredients `Butter, Flour, Milk`, Time `25` | Recipe is added | `Recipe added successfully!` | Pass |
| T5 | 5 | 2 | Display all recipes | Recipes listed with ID, name, ingredients and preparation time | Recipes 101 and 102 displayed with their details | Pass |
| T6 | 6 | 6 | Search Order ID `20` (before update) | Order details shown | `ORDER FOUND` – Customer: Aly, Recipe ID: 102, Quantity: 3, Status: Waiting | Pass |
| T7 | 7 | 7 | Order ID `20`, choose `3` (Update Quantity), new quantity `4` | Quantity updated | `Order updated successfully!` | Pass |
| T8 | 8 | 8 | Cancel Order ID `40` | Order is cancelled | `Order cancelled successfully!` | Pass |
| T9 | 9 | 9 | Display all orders | All recorded orders listed with customer, recipe, quantity and status | Orders 20 (Aly), 30 (Ahmed), 40 (Selim), all Waiting | Pass |
| T10 | 10 | 10 | Display waiting orders (before cancellation) | Oven queue lists the waiting orders in FIFO order | `OVEN QUEUE`: Orders 30, 20, 40 | Pass |
| T11 | 11 | 10 | Display waiting orders (after cancelling Order 40) | Order 40 no longer in the queue | `OVEN QUEUE`: Orders 30, 20 | Pass |
| T12 | 12 | 11 | Process next order | First order in the queue (30) is processed and marked Completed | `Order processed successfully!` Order ID: 30, Recipe: Chocolate Cake, Quantity: 2, Status: Completed | Pass |
| T13 | 13 | 12 | Display queue size | Number of waiting orders | `Queue Size: 3` | Pass |
| T14 | 14 | 13 | Display finished batches | Finished batches listed from the top of the stack | `FINISHED BATCHES`: Order 20 (Chocolate Cake, 3), Order 30 (Croissant, 2) | Pass |
| T15 | 15 | 14 | Show latest finished batch (peek) | Top batch shown without removing it | `Latest Finished Batch` Order ID: 20, Recipe: Chocolate Cake, Quantity: 3 | Pass |
| T16 | 16 | 15 | Remove latest batch (pop) | Top batch is removed | `Removed Batch: Chocolate Cake` | Pass |
| T17 | 17 | 16 | Display stack size | Number of finished batches in the stack | `Stack Size: 2` | Pass |
| T18 | 18 | 17 | BST inorder traversal | Orders in ascending Order ID | Orders 20, 30, 40 | Pass |
| T19 | 19 | 18 | BST preorder traversal | Root first, then left, then right | `Preorder: 30 20 40` | Pass |
| T20 | 20 | 19 | Show statistics | Summary of orders, waiting orders, finished batches and recipes | `Total Orders: 3`, `Waiting Orders: 1`, `Finished Batches: 1`, `Recipes: 2` | Pass |

