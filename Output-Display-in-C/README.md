
# Output Display in C

This repository contains various examples of displaying output in C. It demonstrates the use of `printf` and other techniques to format and display data in C programs.

## Features

- **Basic Output**: Simple usage of `printf` to display strings, integers, and floating-point numbers.
- **Formatted Output**: Detailed examples of format specifiers for integers (`%d`), floats (`%f`), characters (`%c`), strings (`%s`), etc.
- **Escape Sequences**: Usage of special characters like newline (`\n`), tab (`\t`), and others.
- **User Input**: Handling user input and displaying results accordingly.

## Technologies Used

- **C Programming Language**

## Example Code

```c
#include <stdio.h>

int main() {
    // Simple output
    printf("Hello, World!\n");
    
    // Formatted output
    int number = 10;
    float decimal = 3.14;
    printf("Number: %d, Decimal: %.2f\n", number, decimal);
    
    return 0;
}
```

### Output:

```
Hello, World!
Number: 10, Decimal: 3.14
```

## How to Run

1. Clone the repository:
   ```
   git clone https://github.com/Fatima-progmmer/output-display-in-c-
   ```
2. Open any of the `.c` files in your text editor or IDE.
3. Compile and run the code using a C compiler, such as GCC:
   ```bash
   gcc filename.c -o output
   ./output
   ```

## License

This project is open-source and available under the MIT License.
