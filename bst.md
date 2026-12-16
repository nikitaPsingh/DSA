
# Binary Search Tree (BST)

## Code

```cpp
#include <iostream>
#include <vector>
#include <stack>
#include <queue>
#include <algorithm>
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

    // Recursive Inorder Traversal
    void inorder(Node* root) {
        if (root == nullptr) return;

        inorder(root->left);
        cout << root->val << " ";
        inorder(root->right);
    }

    // Iterative Inorder Traversal
    vector<int> inorderI(Node* root) {
        stack<Node*> st;
        Node* curr = root;
        vector<int> result;

        while (curr || !st.empty()) {
            while (curr) {
                st.push(curr);
                curr = curr->left;
            }

            curr = st.top();
            st.pop();
            result.push_back(curr->val);
            curr = curr->right;
        }

        return result;
    }

    // Iterative Preorder Traversal
    vector<int> preorderI(Node* root) {
        stack<Node*> st;
        Node* curr = root;
        vector<int> result;

        st.push(root);
        while (!st.empty()) {
            curr = st.top();
            st.pop();
            result.push_back(curr->val);

            if (curr->right) {
                st.push(curr->right);
            }
            else if (curr->left) {
                st.push(curr->left);
            }
        }

        return result;
    }

    // Iterative Postorder Traversal
    vector<int> postorder(Node* root) {
        stack<Node*> st;
        Node* curr = root;
        vector<int> result;

        st.push(root);
        while (!st.empty()) {
            curr = st.top();
            st.pop();
            result.push_back(curr->val);

            if (curr->left) {
                st.push(curr->left);
            }
            else if (curr->right) {
                st.push(curr->right);
            }
        }

        reverse(result.begin(), result.end());
        return result;
    }

    // Level Order Traversal (BFS)
    vector<vector<int>> levelOrder(Node* root) {
        queue<Node*> q;
        vector<vector<int>> result;

        if (!root) {
            return result;
        }

        q.push(root);

        while (!q.empty()) {
            int n = q.size();
            vector<int> level;

            for (int i = 0; i < n; i++) {
                Node* curr = q.front();
                q.pop();

                level.push_back(curr->val);

                if (curr->left) {
                    q.push(curr->left);
                }
                else if (curr->right) {
                    q.push(curr->right);
                }
            }

            result.push_back(level);
        }

        return result;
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
| Inorder Traversal | O(n) | O(n) |
| Preorder Traversal | O(n) | O(n) |
| Postorder Traversal | O(n) | O(n) |
| Level Order Traversal | O(n) | O(n) |

## Space Complexity

| Operation | Space |
|---|---|
| Iterative Insertion | O(1) |
| Recursive Insertion | O(h) |
| Deletion | O(h) |
| Recursive Inorder | O(h) |
| Iterative Inorder | O(h) |
| Iterative Preorder | O(n) |
| Iterative Postorder | O(n) |
| Level Order | O(n) |

`n` = Number of nodes, `h` = Height of tree.
```
