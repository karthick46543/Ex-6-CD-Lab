# EX-6: IMPLEMENTATION OF THE BACK END OF THE COMPILER

**Experiment Title:** Implementation of the Back End of the Compiler

**Name:** RISHI BALA KARTHICK K  
**Register Number:** 212225040337  
**Department:** Computer Science and Engineering  
**Date:** 08-12-2026

---

## AIM

To write a C program to implement the back end of the compiler and generate target code from intermediate code.

## ALGORITHM

1. Start the program.
2. Get the three-address statements from a text file named `exp6_0337.txt`.
3. Compile the C program using the GCC compiler.
4. Execute the program and provide the path of the intermediate code file.
5. Read and display the intermediate code from the file.
6. Generate the corresponding target code using registers.
7. Display the statements and their corresponding target code.
8. Stop the program.

---

## PROGRAM

### C PROGRAM

**File Name:** `exp6_0337.c`

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

int main() {
    char line[100], var[10], op1[10], op2[10], res[10], op;
    char filename[50];
    FILE *fp;
    int reg = 0;

    printf("Enter the filename of the intermediate code: ");
    scanf("%s", filename);

    fp = fopen(filename, "r");
    if (fp == NULL) {
        printf("Error: Could not open file.\n");
        return 1;
    }

    printf("\nIntermediate Code:\n\n");

    while (fgets(line, sizeof(line), fp)) {
        printf("\t\t%s", line);
    }

    rewind(fp);

    printf("\n\n\tStatement\t\tTarget Code\n\n");

    while (fgets(line, sizeof(line), fp)) {
        // Remove newline if exists
        line[strcspn(line, "\n")] = 0;

        // Example format: t1 = a + b
        if (sscanf(line, "%s = %s %c %s", res, op1, &op, op2) == 4) {
            printf("\t%s\t\tMOV %s, R%d\n", line, op2, reg);
            printf("\t\t\t\t");

            if (op == '+')
                printf("ADD ");
            else if (op == '-')
                printf("SUB ");
            else if (op == '*')
                printf("MUL ");
            else if (op == '/')
                printf("DIV ");
            else
                printf("OP? ");

            printf("%s, R%d\n\n", op1, reg);
            reg++;
        }
    }

    fclose(fp);
    return 0;
}
```

---

## COMPILATION AND EXECUTION

Execute the following commands in PowerShell.

### Step 1: Create the Intermediate Code File

**File Name:** `exp6_0337.txt`

```text
t1 = a + b
t2 = t1 - c
```

### Step 2: Compile the C Program

```powershell
gcc exp6_0337.c -o exp6_0337.exe
```

### Step 3: Execute the Program

```powershell
.\exp6_0337.exe
```

### Step 4: Enter the Input File Path

```text
C:\Dev-Cpp\TDM-GCC-64\bin\exp6_0337.txt
```

---

## OUTPUT

### 1. Intermediate Code

**Input:**

```text
t1 = a + b
t2 = t1 - c
```

### 2. Generated Target Code

**Output:**

<img width="1917" height="558" alt="image" src="https://github.com/user-attachments/assets/2f50d67c-bbaf-4cb3-8fd7-1566090f6116" />

---

## RESULT

Thus, the C program to implement the back end of the compiler was successfully executed, and the target code for the given intermediate code was generated and verified.
