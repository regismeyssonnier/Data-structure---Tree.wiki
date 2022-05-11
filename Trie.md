## 1. Trie

It's a **trie data structure** who keep track of the _**prefix**_ of many string.

## 2. Insertion in the tree

All node of the tree are contained in the **`trie`** structure. The function `Add` insert a string in the tree.

```c++
    void Add(string s) {

	Node* curr = root;

	for (int i = 0; i < s.length(); i++) {
		if (curr->son[(int)s[i]] == NULL) {
			curr->son[(int)s[i]] = new Node();
				
		}

		curr = curr->son[(int)s[i]];
			
	}

	curr->end_mark = true;

    }


```
## 2. Search a prefix

The function `Search` search if the string s have a **prefix** in the tree.

```c++
    bool Search(string s) {
	Node* curr = root;
	if (s.length() == 0)return false;

	for (int i = 0; i < s.length(); i++) {
			
		if (curr->end_mark && i < s.length() -1) {
			return true;
		}
		curr = curr->son[(int)s[i]];
		if (curr == NULL) {
			return false;
		}
			
	}

	return false;

    }


```

## 3. A string Exist in the tree

The function `Exist` **search** in the tree if the string s **exists** in the tree.

```c++
    bool Exist(string s) {

	Node* curr = root;
	if (s.length() == 0)return false;

	for (int i = 0; i < s.length(); i++) {
						
		curr = curr->son[(int)s[i]];
		if (curr == NULL ) {
		
			return false;
		}

	}

	if (curr != NULL && curr->end_mark)
		return true;
	else return false;


    }

```




