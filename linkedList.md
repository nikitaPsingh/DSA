# Singly Linked List

## 1. Node Structure

Each node contains:
- `val` – Stores the data.
- `next` – Pointer to the next node.

```cpp
class Node {
public:
    int val;
    Node* next;

    Node(int v) {
        val = v;
        next = nullptr;
    }
};
```

## 2. Linked List Implementation

```cpp
#include <iostream>
using namespace std;

class LinkedList {
public:
    Node* head;

    LinkedList() {
        head = nullptr;
    }

    // Insert at the end - O(n)
    void push_back(int val) {
        Node* newNode = new Node(val);

        if (head == nullptr) {
            head = newNode;
            return;
        }

        Node* q = head;

        while (q->next != nullptr) {
            q = q->next;
        }

        q->next = newNode;
    }

    // Insert at the beginning - O(1)
    void push_front(int val) {
        Node* newNode = new Node(val);
        newNode->next = head;
        head = newNode;
    }

    // Delete a node by value - O(n)
    void pop(int val) {
        Node* dummy = new Node(-1);
        dummy->next = head;

        Node* prev = dummy;
        Node* q = head;

        while (q != nullptr && q->val != val) {
            prev = q;
            q = q->next;
        }

        if (q == nullptr) {
            delete dummy;
            return;
        }

        prev->next = q->next;
        delete q;

        head = dummy->next;
        delete dummy;
    }

    // Traversal - O(n)
    void traversal() {
        Node* q = head;

        while (q != nullptr) {
            cout << q->val << " ";
            q = q->next;
        }

        cout << endl;
    }
};
```

## 3. Usage

```cpp
int main() {
    LinkedList ll;

    ll.push_back(1);
    ll.push_back(2);
    ll.push_back(3);

    ll.traversal();  // 1 2 3

    ll.push_front(0);
    ll.traversal();  // 0 1 2 3

    ll.pop(2);
    ll.traversal();  // 0 1 3

    return 0;
}
```

## 4. Time Complexity

| Operation | Time Complexity |
|---|---|
| Insertion at beginning | O(1) |
| Insertion at end | O(n) |
| Deletion by value | O(n) |
| Traversal | O(n) |
| Searching | O(n) |
| Access by index | O(n) |

## 5. Important Concepts

- `Node* head` – Stores the address of the first node.
- `head->next` – Accesses the next node.
- `head->val` – Accesses the current node's value.
- `nullptr` – Indicates the end of the list.
- `new Node(val)` – Dynamically creates a new node.
- `delete ptr` – Frees dynamically allocated memory.
- `q = q->next` – Moves the pointer to the next node.
- **Dummy Node** – A temporary node used to simplify insertion and deletion, especially at the head.

## 6. Common Linked List Patterns

| Pattern | Application |
|---|---|
| Dummy Node | Insertion and deletion |
| Two Pointers | Finding nodes from both ends |
| Fast & Slow Pointers | Finding middle and detecting cycles |
| Previous & Current | Reversing a linked list |
| Pointer Reconnection | Merging linked lists |
