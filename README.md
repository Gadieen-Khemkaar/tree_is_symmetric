# Symmetric Binary Tree Checker

## ✅ Problem Statement

Given the root of a binary tree, determine if it is symmetric around its center (i.e., a mirror of itself).

---

## ⚡ Solution Approach

We solve this problem using a **recursive helper function** that checks if two subtrees are mirror images of each other.

### Steps:

1. If both subtrees are null → symmetric at this point.
2. If only one is null → not symmetric.
3. If values match, recursively check:

   * Left subtree of first tree ↔ Right subtree of second tree
   * Right subtree of first tree ↔ Left subtree of second tree

---

## ✅ Code Example

```cpp
class Solution {
public:
    bool isSymmetric(TreeNode* root) {
        if (!root) return true;
        return isMirror(root->left, root->right);
    }

private:
    bool isMirror(TreeNode* t1, TreeNode* t2) {
        if (t1 == nullptr && t2 == nullptr) return true;
        if (t1 == nullptr || t2 == nullptr) return false;
        
        return (t1->val == t2->val) &&
               isMirror(t1->left, t2->right) &&
               isMirror(t1->right, t2->left);
    }
};
```

---

## 📊 Time & Space Complexity

* ✅ Time Complexity: O(n), where n is the number of nodes (each node is visited once).
* ✅ Space Complexity: O(h), where h is the height of the tree (due to recursion stack).

---

## 🎯 Use Cases

* Binary trees where we want to validate structural and value symmetry.
* Suitable for interview questions and competitive coding.

---

## ✅ Example

### Input:

```
       1
     /   \
    2     2
   / \   / \
  3   4 4   3
```

### Output:

```
true (The tree is symmetric)
```

---

## 📝 Notes

* Make sure to handle edge cases like empty trees.
* This recursive solution is elegant and simple for trees of moderate depth.

