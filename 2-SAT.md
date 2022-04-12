## 2 SAT

## 1. ⚰️  The function
```c++
    (bvna)^(navnb)^(avc)^(nbvnc)^(avd) == (x2 ∨ ¬x1)∧(¬x1 ∨ ¬x2)∧(x1 ∨ x3)∧(¬x2 ∨ ¬x3)∧(x1 ∨ x4)

```
The letter are numbered,  1 to n =  _**negative**_ n to 2*n _**positive term**_.

In SAT with 4 variables :
```c++
     na have the place 1 and a 5
     nb have the place 2 and b 6
     na have the place 3 and a 7
     na have the place 4 and a 8
```

## 2. 📈  The graph 👍 

This is the **graph** represented in an _**adjacency list**_.

```c++
    i : 1 = 7 8

    i : 2 = 1

    i : 3 = 5

    i : 4 = 5

    i : 5 = 6 2

    i : 6 = 1 3

    i : 7 = 2

    i : 8 =
```

## 3. 🍇  Strongly connected components

This is the _**strongly connected components**_ of the graph 💯 and the value 🍡 of the variable of the SAT problem.
```c++
    8

    7 2 1

    6 3 5

    4

    d = true

    a = false

    b = false

    c = true

    6 1 ^ 1 2 ^ 5 7 ^ 2 3 ^ 5 8 ^
```
## 4. 🧾 Final result:

This is the output verified by _**2 methods**_ 👍 
```c++
    TRUE

    RTRUE

```
