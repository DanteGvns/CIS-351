Dante Givens Exam 3 Cheet Sheet

**Integer arrays:** Each element is **4 bytes**.

### `if / else if / else`: classify a signed integer

```mips
# $s0 = x; $s1 = result
        slt   $t0, $s0, $zero     # x < 0?
        beq   $t0, $zero, nonneg  # If false, test the next case.
        addi  $s1, $zero, -1      # if (x < 0): result = -1
        j     done
nonneg:
        bne   $s0, $zero, positive
        add   $s1, $zero, $zero   # else if (x == 0): result = 0
        j     done
positive:
        addi  $s1, $zero, 1       # else: result = 1
done:
        move  $v0, $s1            # final answer in $v0
```

### `for` loop: sum the integers from 0 up to (but not including) `n`

```mips
# $s0 = n; $s1 = sum; $t0 = i
        add   $s1, $zero, $zero   # sum = 0
        add   $t0, $zero, $zero   # i = 0
test:
        slt   $t1, $t0, $s0       # i < n?
        beq   $t1, $zero, done    # Exit before the body if false.
        add   $s1, $s1, $t0       # sum += i
        addi  $t0, $t0, 1         # ++i
        j     test
done:
        move  $v0, $s1            # final answer in $v0
```
