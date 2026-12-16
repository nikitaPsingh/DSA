
# Binary Search Tree (BST)

## Code

```cpp
#include <iostream>
using namespace std;

class Node {
public:
    Node* left;
    Node* right;
    int val;

    Node(int v) {
        val = v;
        left = nullptr;
        right = nullptr;
    }
};

class BST {
public:
    Node* root;

    BST() {
        root = nullptr;
    }

    // Iterative Insertion
    void insertNode(int val) {
        if (root == nullptr) {
            root = new Node(val);
            return;
        }

        Node* q = root;
        while (q) {
            if (val > q->val) {
                if (q->right == nullptr) {
                    q->right = new Node(val);
                    return;
                }
                q = q->right;
            } else {
                if (q->left == nullptr) {
                    q->left = new Node(val);
                    return;
                }
                q = q->left;
            }
        }
    }

    // Recursive Insertion
    Node* insertNodeRecursive(Node* root, int val) {
        if (root == nullptr) {
            return new Node(val);
        }

        if (root->val < val) {
            root->right = insertNodeRecursive(root->right, val);
        } else {
            root->left = insertNodeRecursive(root->left, val);
        }

        return root;
    }

    // Find Maximum Node
    Node* maxNode(Node* root) {
        Node* q = root;
        while (q->right != nullptr) {
            q = q->right;
        }
        return q;
    }

    // Recursive Deletion
    Node* deleteNodeR(Node* root, int val) {
        if (root == nullptr) return nullptr;

        if (root->val == val) {
            if (root->left == nullptr) {
                Node* temp = root->right;
                delete root;
                return temp;
            }
            else if (root->right == nullptr) {
                Node* temp = root->left;
                delete root;
                return temp;
            }
            else {
                Node* max = maxNode(root->left);
                root->val = max->val;
                root->left = deleteNodeR(root->left, max->val);
            }
        }
        else if (val > root->val) {
            root->right = deleteNodeR(root->right, val);
        }
        else {
            root->left = deleteNodeR(root->left, val);
        }

        return root;
    }

    // Inorder Traversal
    void inorder(Node* root) {
        if (root == nullptr) return;

        inorder(root->left);
        cout << root->val << " ";
        inorder(root->right);
    }
};

int main() {
    BST bst;

    bst.root = bst.insertNodeRecursive(bst.root, 5);
    bst.root = bst.insertNodeRecursive(bst.root, 3);
    bst.root = bst.insertNodeRecursive(bst.root, 7);
    bst.root = bst.insertNodeRecursive(bst.root, 1);
    bst.root = bst.insertNodeRecursive(bst.root, 6);
    bst.root = bst.insertNodeRecursive(bst.root, 4);

    bst.root = bst.deleteNodeR(bst.root, 5);

    bst.inorder(bst.root);

    return 0;
}
```

## Time Complexity

| Operation | Average | Worst |
|---|---|---|
| Insertion | O(log n) | O(n) |
| Deletion | O(log n) | O(n) |
| Find Maximum | O(log n) | O(n) |
| Inorder | O(n) | O(n) |
