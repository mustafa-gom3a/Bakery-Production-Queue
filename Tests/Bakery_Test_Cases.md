# CS_212_Bakery_Production_Queue — Testing Table

**Project:** #95 Bakery Production Queue (CS212 – Data Structures)
**Structure mapping:** Linked List → Recipes | Queue → Orders awaiting ovens | Stack → Finished batches | BST → Order lookup by ID

> This table covers only the tests shown in the execution screenshots (Screenshots 1–26).

| ID | Screenshot | Menu Choice | Test Input | Expected Output | Actual Output | Outcome |
|----|-----------|-------------|-----------|-----------------|---------------|---------|
| T1 | 1 | — | Run the program | Main menu with all operations (1–19, 0) and input prompt | Main menu displayed with Recipe, Order, Queue, Stack, BST and System sections | Pass |
| T2 | 2 | 1 | Recipe ID `101`, Name `Chocolate Cake`, Ingredients `Chocolate, Milk, Flour`, Time `45` | Recipe is added | `Recipe added successfully!` | Pass |
| T3 | 3 | 1 | Recipe ID `102`, Name `Vanilla Cake`, Ingredients `Vanilla, Milk, Flour`, Time `35` | Recipe is added | `Recipe added successfully!` | Pass |
| T4 | 4 | 1 | Recipe ID `103`, Name `croissant`, Ingredients `Butter, Flour, Milk`, Time `25` | Recipe is added | `Recipe added successfully!` | Pass |
| T5 | 5 | 2 | Display all recipes | All recipes listed in insertion order with ID, name, ingredients and preparation time | `RECIPES`: 101 (Chocolate Cake, 45 min), 102 (Vanilla Cake, 35 min), 103 (Croissant, 25 min) | Pass |
| T6 | 6 | 3 | Recipe Name `Croissant` | Recipe details shown (search by exact name) | `Recipe Found!` ID: 103, Name: Croissant, Ingredients: Butter , Milk , Flour, Preparation Time: 25 minutes | Pass |
| T7 | 7 | 4 | Recipe ID `103` (not used by any order) | Recipe is removed from the list | `Recipe deleted successfully!` | Pass |
| T8 | 8 | 1 | Recipe ID `104`, Name `Donut`, Ingredients `Cocoa , Milk , Eggs`, Time `25` | Recipe is added | `Recipe added successfully!` | Pass |
| T9 | 9 | 5 | Order ID `20`, Customer `Ali`, Recipe ID `101`, Quantity `3` | Order is added to the BST and the oven queue with status Waiting | `Order added successfully!` / `Order is now waiting for the oven.` | Pass |
| T10 | 10 | 5 | Order ID `30`, Customer `Ahmed`, Recipe ID `102`, Quantity `2` | Order is added to the BST and the oven queue with status Waiting | `Order added successfully!` / `Order is now waiting for the oven.` | Pass |
| T11 | 11 | 5 | Order ID `40`, Customer `Ziad`, Recipe ID `104`, Quantity `1` | Order is added to the BST and the oven queue with status Waiting | `Order added successfully!` / `Order is now waiting for the oven.` | Pass |
| T12 | 12 | 6 | Search Order ID `30` | Order details are shown (BST search by ID) | `ORDER FOUND` – Order ID: 30, Customer: Ahmed, Recipe ID: 102, Quantity: 2, Status: Waiting | Pass |
| T13 | 13 | 7 | Order ID `20`, sub-choice `3` (Update Quantity), new quantity `4` | Quantity of the waiting order is updated | `Order updated successfully!` | Pass |
| T14 | 14 | 8 | Cancel Order ID `50` (non-existent) | Cancellation refused with a safe message | `Order not found!` | Pass |
| T15 | 15 | 9 | Display all orders | All orders listed in ascending Order ID with customer, recipe, quantity and status | `ALL ORDERS`: Order 20 (Ali, Recipe 101, Qty 4, Waiting), Order 30 (Ahmed, Recipe 102, Qty 2, Waiting), Order 40 (Ziad, Recipe 104, Qty 1, Waiting) | Pass |
| T16 | 16 | 10 | Display waiting orders | Oven queue lists the waiting orders in FIFO order (order of arrival) | `OVEN QUEUE`: Order 20 (Ali, Qty 4), Order 30 (Ahmed, Qty 2), Order 40 (Ziad, Qty 1) | Pass |
| T17 | 17 | 11 | Process next order | First order in the queue (Order 20) is processed, marked Completed and pushed to the finished-batches stack | `Order processed successfully!` Order ID: 20, Recipe: Chocolate Cake, Quantity: 4, Status: Completed | Pass |
| T18 | 18 | 12 | Display queue size (after processing Order 20) | Number of orders still waiting in the queue | `Queue Size: 2` | Pass |
| T19 | 19 | 13 | Display finished batches | Finished batches listed from the top of the stack (latest first) | `FINISHED BATCHES`: Order ID: 20, Recipe: Chocolate Cake, Quantity: 4 | Pass |
| T20 | 20 | 11 | Process next order (second time) | Next order in the queue (Order 30) is processed, marked Completed and pushed to the stack | `Order processed successfully!` Order ID: 30, Recipe: Vanilla Cake, Quantity: 2, Status: Completed | Pass |
| T21 | 21 | 14 | Show latest finished batch (peek) | Top of the stack shown without removing it (LIFO: last processed order is on top) | `Latest Finished Batch` Order ID: 30, Recipe: Vanilla Cake, Quantity: 2 | Pass |
| T22 | 22 | 16 | Display stack size (after processing Orders 20 and 30) | Number of finished batches in the stack | `Stack Size: 2` | Pass |
| T23 | 23 | 17 | BST inorder traversal | Orders displayed in ascending Order ID | `Inorder:` Order 20 (Ali, Recipe 101, Qty 4, Completed), Order 30 (Ahmed, Recipe 102, Qty 2, Completed), Order 40 (Ziad, Recipe 104, Qty 1, Waiting) | Pass |
| T24 | 24 | 18 | BST preorder traversal | Root first, then left subtree, then right subtree | `Preorder: 20 30 40` | Pass |
| T25 | 25 | 19 | Show statistics | Summary of orders, waiting orders, finished batches and recipes | `SYSTEM STATISTICS`: Total Orders: 3, Waiting Orders: 1, Finished Batches: 2, Recipes: 3 | Pass |
| T26 | 26 | 0 | Exit | Program terminates safely | `Thank you for using Bakery System!` (program exited with code 0) | Pass |
