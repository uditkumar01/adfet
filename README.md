# adfet

A lightweight C header-only library that provides Python-like utility functions for arrays and strings. **adfet** simplifies common operations like sorting, slicing, printing, and comparing arrays with an intuitive API.

## ✨ Features

- **Type Detection** - Get the type of any variable at compile time
- **Universal Length** - Get length of both integer and character arrays
- **Easy Printing** - Print arrays with optional custom separators
- **String Replace** - Replace characters in strings with control over occurrence count
- **Array Slicing** - Extract portions of arrays with optional step parameter
- **Fast Sorting** - TimSort implementation for both ascending and descending order
- **Array Comparison** - Compare arrays with optional detailed mismatch reporting

## 📦 Installation

### Option 1: Copy to Include Directory

1. Download the `adfet.h` file
2. Copy it to your compiler's include directory:
   - **GCC (Linux)**: `/usr/include/` or `/usr/local/include/`
   - **MinGW (Windows)**: `C:\MinGW\include\`
   - **CodeBlocks**: `CodeBlocks/MinGW/include/`

### Option 2: Local Include

1. Download `adfet.h` to your project directory
2. Include it with quotes instead of angle brackets:

```c
#include "adfet.h"
```

## 🚀 Usage

Include the header in your C file:

```c
#include <stdio.h>
#include <stdlib.h>
#include <adfet.h>

int main() {
    int arr[] = {5, 2, 8, 1, 9};
    sort(arr, 5);
    print(arr, 5, ' ');  // Output: 1 2 5 8 9
    return 0;
}
```

## 📖 API Reference

### `type_of(expr)`

Returns the type of a variable as a string.

```c
int *a;
printf("%s", type_of(a));  // Output: int*

char *s;
printf("%s", type_of(s));  // Output: char*
```

**Supported types:** `char`, `int`, `short`, `long`, `float`, `double`, and their unsigned variants, plus pointer types up to 4 levels of indirection.

---

### `len(array)`

Returns the length of an array. Works for both integer and character arrays.

```c
int a[] = {1, 2, 32, 3, 2, 23, 9, 3, 2};
printf("%d", len(a));  // Output: 9

char s[] = "hello hi";
printf("%d", len(s));  // Output: 8
```

> **Note:** Only works with 1D arrays.

---

### `print(array, size [, separator])`

Prints array elements with an optional separator character.

```c
int a[] = {1, 2, 32, 3, 2, 23, 9, 3, 2};

print(a, len(a));           // Output: 12323223932
print(a, len(a), ' ');      // Output: 1 2 32 3 2 23 9 3 2
print(a, len(a), ':');      // Output: 1:2:32:3:2:23:9:3:2
```

---

### `replace(string, old_char, new_char [, count])`

Replaces characters in a string. Optionally specify how many occurrences to replace.

```c
char s[] = "hello";

replace(s, 'l', '#');       // s becomes "he##o" (all occurrences)
print(s, len(s));           // Output: he##o
```

```c
char s[] = "hello";

replace(s, 'l', '#', 1);    // s becomes "he#lo" (only first occurrence)
print(s, len(s));           // Output: he#lo
```

> **Important:** Use character arrays (`char s[]`), not pointers (`char *s`), to avoid bus errors.

---

### `slice(array, start, end [, step])`

Extracts a portion of an array. Returns a pointer to a new array.

```c
int a[] = {1, 2, 32, 3, 2, 23, 9, 3, 2};
int *p;

p = slice(a, 3, 7);
print(p, 7 - 3, ' ');       // Output: 3 2 23 9
```

With step parameter:

```c
int a[] = {1, 2, 32, 3, 2, 23, 9, 3, 2};
int *p;

p = slice(a, 0, 7, 2);
print(p, (7 - 0 + 1) / 2, ' ');  // Output: 1 32 2 9
```

---

### `sort(array, size [, order])`

Sorts an array using TimSort algorithm (hybrid of merge sort and insertion sort).

**Ascending order (default):**
```c
int a[] = {1, 2, 32, 3, 2, 23, 9, 3, 2};

sort(a, len(a));
print(a, len(a), ' ');      // Output: 1 2 2 2 3 3 9 23 32
```

**Descending order:**
```c
int a[] = {1, 2, 32, 3, 2, 23, 9, 3, 2};

sort(a, len(a), -1);
print(a, len(a), ' ');      // Output: 32 23 9 3 3 2 2 2 1
```

Works with character arrays too:
```c
char s[] = "hello";

sort(s, len(s));
print(s, len(s));           // Output: ehllo
```

---

### `compare(array1, size1, array2, size2 [, verbose])`

Compares two arrays. Returns `1` if equal, `0` if different.

```c
int a[] = {1, 2, 32, 3, 2, 23, 9, 3, 2};
int b[] = {1, 2, 3, 3, 2, 23, 9, 3, 2};

printf("%d\n", compare(a, len(a), b, len(b)));  // Output: 0
```

With verbose mode to show mismatch location:
```c
int a[] = {1, 2, 32, 3, 2, 23, 9, 3, 2};
int b[] = {1, 2, 3, 3, 2, 23, 9, 3, 2};

printf("%d\n", compare(a, len(a), b, len(b), 1));
// Output: 
// Element 2 is not matching.
// 0
```

---

## 📋 Complete Example

```c
#include <stdio.h>
#include <stdlib.h>
#include <adfet.h>

int main() {
    // Working with integer arrays
    int numbers[] = {64, 34, 25, 12, 22, 11, 90};
    int size = len(numbers);
    
    printf("Original array: ");
    print(numbers, size, ' ');
    printf("\n");
    
    // Sort in ascending order
    sort(numbers, size);
    printf("Sorted (asc): ");
    print(numbers, size, ' ');
    printf("\n");
    
    // Sort in descending order
    sort(numbers, size, -1);
    printf("Sorted (desc): ");
    print(numbers, size, ' ');
    printf("\n");
    
    // Slice the array
    int *sliced = slice(numbers, 2, 5);
    printf("Sliced [2:5]: ");
    print(sliced, 3, ' ');
    printf("\n");
    
    // Working with strings
    char greeting[] = "hello world";
    printf("\nOriginal string: %s\n", greeting);
    
    replace(greeting, 'o', '0');
    printf("After replace: %s\n", greeting);
    
    // Compare arrays
    int arr1[] = {1, 2, 3};
    int arr2[] = {1, 2, 3};
    int arr3[] = {1, 2, 4};
    
    printf("\narr1 == arr2? %d\n", compare(arr1, 3, arr2, 3));  // 1
    printf("arr1 == arr3? %d\n", compare(arr1, 3, arr3, 3));    // 0
    
    return 0;
}
```

## 🔧 Technical Details

- **Sorting Algorithm:** TimSort with RUN size of 32
- **Type Detection:** Uses C11 `_Generic` selection
- **Memory:** `slice()` allocates memory dynamically - remember to `free()` when done

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## 📄 License

This project is open source and available for anyone to use and contribute to.

## 👤 Author

**Udit Kumar** - [@uditkumar01](https://github.com/uditkumar01)

---

⭐ If you find this library useful, consider giving it a star!
