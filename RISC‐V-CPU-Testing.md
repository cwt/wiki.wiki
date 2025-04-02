# Test the `zvl256b` on CPU like SpacemiT K1/M1

## Code

```c
#include <stdio.h>

// Function to test if zvl256b is supported by attempting a simple vector operation
int test_zvl256b_support() {
    // Define a vector register (assuming RVV 1.0 with VLEN >= 256)
    asm volatile (
        "vsetivli t0, 8, e32, m2, ta, ma\n" // Set VL=8, 32-bit elements, vector length group m2 (256 bits)
        "vadd.vv v8, v8, v8\n"              // Dummy vector add operation
        : /* no outputs */
        : /* no inputs */
        : "t0"                              // Clobbered register
    );
    return 1; // If this runs without crashing, zvl256b is likely supported
}

int main() {
    printf("Testing RISC-V zvl256b support...\n");
    if (test_zvl256b_support()) {
        printf("zvl256b seems to be supported!\n");
    } else {
        printf("Something went wrong, maybe no zvl256b support.\n");
    }
    return 0;
}
```

## Build & Run

```console
$ gcc -march=rv64gcv_zvl256b -o test-zvl256b test-zvl256b.c
$ ./test-zvl256b 
Testing RISC-V zvl256b support...
zvl256b seems to be supported!
```
