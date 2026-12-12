# Bakery Production Queue — Testing Table

**Project:** #95 Bakery Production Queue (CS212 – Data Structures)
**Source file:** `BakeryProductionQueue.cpp`
**Structure mapping:** Linked List → Recipes | Queue → Orders awaiting ovens | Stack → Finished batches | BST → Order lookup by ID

> All "Actual Output" values were captured by compiling and running the submitted code (`g++ -std=c++11`). Prompt text (`Enter Your Choice:` etc.) and the menu are omitted for readability.

---

## 1. Normal Operation

| ID | Menu | Test Input | Expected Output | Actual Output | Outcome |
|----|------|-----------|-----------------|---------------|---------|
| N1 | 1 | ID `101`, Name `Chocolate Cake`, Ingredients `Chocolate, Milk, Flour`, Time `45` | Recipe is added | `Recipe added successfully!` | Pass |
| N2 | 1 | Add recipes `102` (Vanilla Cake, 35) and `103` (Croissant, 25) | Both recipes added at the end of the list | `Recipe added successfully!` (x2) | Pass |
| N3 | 2 | Display recipes | All 3 recipes shown in insertion order (101, 102, 103) | Recipes 101, 102, 103 displayed with ID, name, ingredients, time | Pass |
| N4 | 3 | Search name `Vanilla Cake` | Recipe 102 details shown | `Recipe Found!` ID: 102, Name: Vanilla Cake, Preparation Time: 35 minutes | Pass |
| N5 | 5 | Order `20`, Customer `Aly`, Recipe `102`, Qty `3` | Order added to BST and queue with status Waiting | `Order added successfully!` / `Order is now waiting for the oven.` | Pass |
| N6 | 5 | Add orders `30` (Ahmed, 101, 2) and `40` (Selim, 103, 1) | Both orders accepted | `Order added successfully!` (x2) | Pass |
| N7 | 6 | Search Order ID `20` | Order details shown | `ORDER FOUND` – Customer: Aly, Recipe ID: 102, Quantity: 3, Status: Waiting | Pass |
| N8 | 7 → 3 | Order `20`, new quantity `4` | Quantity updated | `Order updated successfully!` (search shows Quantity: 4) | Pass |
| N9 | 7 → 1 | Order `20`, new name `Mona` | Customer name updated | `Order updated successfully!` | Pass |
| N10 | 7 → 2 | Order `20`, new recipe `103` | Recipe updated | `Order updated successfully!` (search shows Recipe ID: 103) | Pass |
| N11 | 9 | Display all orders | Orders listed in ascending ID order | Orders 20, 30, 40 listed in ascending order | Pass |
| N12 | 10 | Display waiting orders | Orders shown in FIFO order | `OVEN QUEUE`: 20, 30, 40 (order of arrival) | Pass |
| N13 | 12 | Queue size (3 waiting) | `Queue Size: 3` | `Queue Size: 3` | Pass |
| N14 | 8 | Cancel Order `40` | Removed from BST and queue | `Order cancelled successfully!` | Pass |
| N15 | 17 | Inorder traversal | Orders in ascending ID order | Orders listed in ascending order of Order ID | Pass |
| N16 | 18 | Preorder traversal (root 30, children 20, 40) | `30 20 40` | `Preorder: 30 20 40` | Pass |
| N17 | 19 | Show statistics | Counts of orders, waiting, finished batches, recipes | `Total Orders`, `Waiting Orders`, `Finished Batches`, `Recipes` shown correctly | Pass |
| N18 | 4 | Delete Recipe `101` (not used by any order) | Recipe removed from the list | `Recipe deleted successfully!` (display no longer shows 101) | Pass |
| N19 | 0 | Exit | Program ends safely | `Thank you for using Bakery System!` | Pass |

---

## 2. Queue (FIFO) and Stack (LIFO) Behaviour

| ID | Menu | Test Input | Expected Output | Actual Output | Outcome |
|----|------|-----------|-----------------|---------------|---------|
| Q1 | 11 | Process next (queue: 20, 30, 40) | Order 20 (first in) processed, status Completed | `Order processed successfully!` Order ID: 20, Recipe: Vanilla Cake, Qty: 3, Status: Completed | Pass |
| Q2 | 11 | Process next again | Order 30 processed (FIFO) | Order ID: 30, Recipe: Chocolate Cake, Status: Completed | Pass |
| Q3 | 12 | Queue size after 2 processed | `Queue Size: 1` | Queue size decreased with each processing (reaches `0` after the 3rd) | Pass |
| S1 | 13 | Display finished batches after processing 20, 30, 40 | Latest first (LIFO): 40, 30, 20 | `FINISHED BATCHES`: 40 (Croissant), 30 (Chocolate Cake), 20 (Vanilla Cake) | Pass |
| S2 | 14 | Peek at the top | Order 40 shown, nothing removed | `Latest Finished Batch` Order ID: 40, Recipe: Croissant, Quantity: 1 | Pass |
| S3 | 16 | Stack size | `Stack Size: 3` | `Stack Size: 3` | Pass |
| S4 | 15 | Pop | Top batch (40) removed | `Removed Batch: Croissant` | Pass |
| S5 | 16 | Stack size after pop | `Stack Size: 2` | `Stack Size: 2` | Pass |
| S6 | 13 | Display stack after pop | Order 30 now on top | 30 (Chocolate Cake) then 20 (Vanilla Cake) | Pass |

---

## 3. Empty-Structure Tests

| ID | Menu | Test Input | Expected Output | Actual Output | Outcome |
|----|------|-----------|-----------------|---------------|---------|
| E1 | 2 | Display recipes (no recipes) | Safe message | `No recipes available.` | Pass |
| E2 | 3 | Search recipe by name (empty list) | Safe message | `No recipes available.` | Pass |
| E3 | 4 | Delete recipe `1` (empty list) | Safe message | `Recipe not found!` | Pass |
| E4 | 5 | Add order with no recipes | Order refused | `Add at least one recipe first!` | Pass |
| E5 | 6 | Search order `1` (empty BST) | Safe message | `Order not found!` | Pass |
| E6 | 7 | Update order `1` (empty BST) | Safe message | `Order not found!` | Pass |
| E7 | 8 | Cancel order `1` (empty BST) | Safe message | `Order not found!` | Pass |
| E8 | 9 | Display all orders (empty) | Safe message | `No orders available.` | Pass |
| E9 | 10 | Display waiting orders (empty queue) | Safe message | `No orders waiting for the oven.` | Pass |
| E10 | 11 | Process next (empty queue) | Safe message | `No orders waiting for the oven!` | Pass |
| E11 | 12 | Queue size (empty) | `Queue Size: 0` | `Queue Size: 0` | Pass |
| E12 | 13 | Display finished batches (empty stack) | Safe message | `No finished batches.` | Pass |
| E13 | 14 | Peek (empty stack) | Safe message | `No finished batches available.` | Pass |
| E14 | 15 | Pop (empty stack) | Safe message | `Stack is empty!` | Pass |
| E15 | 16 | Stack size (empty) | `Stack Size: 0` | `Stack Size: 0` | Pass |
| E16 | 17 / 18 | Inorder / Preorder (empty BST) | Safe message | `BST is empty!` | Pass |
| E17 | 19 | Statistics on a fresh system | All counters equal 0 | Total Orders: 0, Waiting: 0, Finished: 0, Recipes: 0 | Pass |

---

## 4. Boundary and Single-Item Tests

| ID | Menu | Test Input | Expected Output | Actual Output | Outcome |
|----|------|-----------|-----------------|---------------|---------|
| B1 | 5, 17, 18 | One order only (ID 20) | BST has root only; traversals show one node | Inorder shows only Order 20; `Preorder: 20` | Pass |
| B2 | 8, 17, 10 | Cancel the only order (root-only BST) | BST and queue become empty | `Order cancelled successfully!` → `BST is empty!` / `No orders waiting for the oven.` | Pass |
| B3 | 19 | Statistics after cancelling the only order | Orders and queue return to 0, recipes unchanged | Total Orders: 0, Waiting: 0, Recipes: 2 | Pass |
| B4 | 5, 8, 18 | Insert 30, 20, 40, 10, 25 then cancel root `30` (two children) | Inorder successor (40) replaces the root | Preorder before: `30 20 10 25 40` → after: `40 20 10 25` | Pass |
| B5 | 8, 10 | Cancel a middle order in the queue | Queue keeps the remaining order and links | Remaining queue: 20, 40, 10, 25 (cancelled 30 removed) | Pass |
| B6 | 11, 12 | Process the last order in the queue | Queue becomes empty (front and rear reset) | `Queue Size: 0`, later orders can still be added | Pass |

---

## 5. Invalid Data Tests

| ID | Menu | Test Input | Expected Output | Actual Output | Outcome |
|----|------|-----------|-----------------|---------------|---------|
| I1 | Main | `abc` | Rejected, re-prompt | `Invalid input! Enter a valid number.` | Pass |
| I2 | Main | `99` | Invalid choice message | `Invalid choice! Try again.` | Pass |
| I3 | Main | `-1` | Invalid choice message | `Invalid choice! Try again.` | Pass |
| I4 | Main | Empty line | Rejected, re-prompt | `Invalid input! Enter a valid number.` | Pass |
| I5 | Main | `3.5` | Rejected, re-prompt | `Invalid input! Enter a valid number.` | Pass |
| I6 | 1 | Duplicate Recipe ID `101` | Rejected | `Invalid or duplicate Recipe ID!` | Pass |
| I7 | 1 | Recipe ID `0` | Rejected | `Invalid or duplicate Recipe ID!` | Pass |
| I8 | 1 | Recipe ID `-5` | Rejected | `Invalid or duplicate Recipe ID!` | Pass |
| I9 | 1 | Recipe ID `abc`, then `0` | Re-prompt, then rejected | `Invalid input! Enter a valid number.` then `Invalid or duplicate Recipe ID!` | Pass |
| I10 | 1 | Preparation time `0` | Rejected, no node saved | `Invalid preparation time!` | Pass |
| I11 | 1 | Empty recipe name, then `Vanilla Cake` | Re-prompt until text entered | `Input cannot be empty!` then recipe added | Pass |
| I12 | 3 | Search `Pizza` (not in list) | Not found message | `Recipe not found!` | Pass |
| I13 | 4 | Delete recipe `999` | Not found message | `Recipe not found!` | Pass |
| I14 | 4 | Delete recipe `abc` then `999` | Re-prompt, then not found | `Invalid input! Enter a valid number.` then `Recipe not found!` | Pass |
| I15 | 4 | Delete recipe `102` used by an order | Deletion blocked | `Cannot delete this recipe!` / `It is used by an existing order.` | Pass |
| I16 | 5 | Duplicate Order ID `20` | Rejected | `Invalid or duplicate Order ID!` | Pass |
| I17 | 5 | Order ID `0` | Rejected | `Invalid or duplicate Order ID!` | Pass |
| I18 | 5 | Order ID `-4` | Rejected | `Invalid or duplicate Order ID!` | Pass |
| I19 | 5 | Order ID `abc`, then `55` | Re-prompt, then accepted | `Invalid input! Enter a valid number.` then order added | Pass |
| I20 | 5 | Empty customer name | Re-prompt | `Input cannot be empty!` then order added | Pass |
| I21 | 5 | Non-existent Recipe ID `999` | Order refused | `Recipe does not exist!` | Pass |
| I22 | 5 | Quantity `0` | Order refused | `Invalid quantity!` | Pass |
| I23 | 5 | Quantity `xyz`, then `2` | Re-prompt, then accepted | `Invalid input! Enter a valid number.` then order added | Pass |
| I24 | 6 | Search Order `99` (missing) | Not found message | `Order not found!` | Pass |
| I25 | 7 | Update non-existent Order `99` | Not found message | `Order not found!` | Pass |
| I26 | 7 → 2 | New Recipe ID `999` | Update refused | `Recipe not found!` | Pass |
| I27 | 7 → 3 | New quantity `-2` | Update refused | `Invalid quantity!` | Pass |
| I28 | 7 | Sub-menu choice `7` | Invalid choice message | `Invalid choice!` | Pass |
| I29 | 8 | Cancel the same order twice | Second attempt refused | `Order not found!` | Pass |
| I30 | 7 | Update a Completed order (30) | Update refused | `Only waiting orders can be updated!` | Pass |
| I31 | 8 | Cancel a Completed order (30) | Cancel refused | `Only waiting orders can be cancelled!` | Pass |

---

## 6. Integration Tests (Linked List + Queue + BST + Stack)

| ID | Scenario | Steps | Expected Output | Actual Output | Outcome |
|----|----------|-------|-----------------|---------------|---------|
| X1 | Full order life cycle | Add recipe → add order → search order → process → display finished batches | Order is stored in BST, queued, then moved to the stack with status Completed | Order found as Waiting, then processed as Completed, then appears at the top of the stack | Pass |
| X2 | Queue/BST synchronisation on cancel | Add orders 20, 30, 40 → cancel 40 → display queue and BST | Order 40 disappears from both queue and BST | Queue shows 20, 30; BST (display all) shows 20, 30 | Pass |
| X3 | Update reflected in queue | Update quantity/name of a waiting order → display queue | Queue shows the updated values (queue stores IDs only) | Queue shows Customer: Mona and Quantity: 4 after the update | Pass |
| X4 | Recipe linked to orders | Add order using recipe 102 → try to delete recipe 102 | Recipe protected while an order references it | `Cannot delete this recipe!` | Pass |
| X5 | Recipe name carried to stack | Process an order → check finished batch | Stack node holds the recipe **name** from the linked list | `Recipe: Vanilla Cake` for Order 20 | Pass |
| X6 | Consistent statistics | Add 3 orders, process 2, show statistics | Total 3, Waiting 1, Finished 2 | Counters match the queue size, stack size and BST count | Pass |
| X7 | Pop does not remove the order record | Process orders → pop all batches → statistics | Stack empties, BST still holds the orders | Finished Batches: 0, Total Orders: 3 | Pass |

---

## 7. Algorithm and Complexity Demonstration

| ID | Operation | Test | Expected Result | Actual Output | Outcome |
|----|-----------|------|-----------------|---------------|---------|
| A1 | BST search by ID (`searchOrder`) | Search Order 20 and 99 | Found / not found; average O(log n), worst O(n) | `ORDER FOUND` / `Order not found!` | Pass |
| A2 | BST inorder traversal | Insert 30, 20, 40, 10, 25 | Sorted output: 10, 20, 25, 40 | Orders printed in ascending ID order | Pass |
| A3 | BST preorder traversal | Same tree | `30 20 10 25 40` | `Preorder: 30 20 10 25 40` | Pass |
| A4 | Queue enqueue / dequeue | Add 3 orders, process 1 | O(1) each; first order leaves first | Order 20 (the earliest) processed first | Pass |
| A5 | Stack push / pop / peek | Process 3 orders, peek, pop | O(1) each; last order leaves first | Order 40 on top, popped first | Pass |
| A6 | Linked-list recipe search | Search by ID (internal, used by add order) and by name | O(n) | Existing recipes found, missing ones rejected | Pass |

### Big-O Summary

| Operation | Structure | Time Complexity |
|-----------|-----------|-----------------|
| Add recipe (append at tail) | Linked List | O(n) |
| Search recipe by ID / name | Linked List | O(n) |
| Delete recipe | Linked List | O(n) (+ O(n) usage check in BST) |
| Insert / search / delete order | BST | O(log n) average, O(n) worst case |
| Inorder / preorder traversal | BST | O(n) |
| Enqueue / dequeue | Queue | O(1) |
| Cancel order (remove from queue) | Queue | O(n) |
| Queue size / stack size | Queue / Stack | O(n) (counted by traversal) |
| Push / pop / peek | Stack | O(1) |

---

## 8. Observations and Limitations (found during testing)

1. **Input at end-of-file:** `readInt` and `readText` loop forever if input ends (EOF) without choosing `0`. This does not affect normal keyboard use.
2. **Case-sensitive recipe search:** searching `vanilla cake` does not find `Vanilla Cake` (exact match only).
3. **Recipes stay locked:** a recipe used by any order (even a Completed one) cannot be deleted, because completed orders remain in the BST.
4. **Unbalanced BST:** inserting IDs in ascending order makes the tree behave like a linked list, so search becomes O(n).
5. **No persistence:** all data is stored in memory and is lost when the program exits.
