<div align="center">

# 🔀 push_swap

**Sort a stack of integers using a minimal set of operations. Algorithmic elegance required.**

![C](https://img.shields.io/badge/language-C-blue?style=for-the-badge&logo=c)
![42](https://img.shields.io/badge/school-42-black?style=for-the-badge)
![Score](https://img.shields.io/badge/score-100%2F100-brightgreen?style=for-the-badge)

**[Open the visualizer](https://houdaifa.dev/work/push-swap/)**, demo by [Houdaifa Drahm](https://houdaifa.dev/)

</div>

---

## 🧠 What is push_swap?

`push_swap` is a sorting algorithm project. Given a stack of integers (**stack A**), you must sort them using a second auxiliary stack (**stack B**) and a limited set of operations — with as **few moves as possible**.

This project is pure algorithmic thinking: efficiency, optimization, and a deep understanding of sorting strategies.

---

## ⚙️ Allowed Operations

| Operation | Effect |
|-----------|--------|
| `sa` | Swap top 2 elements of stack A |
| `sb` | Swap top 2 elements of stack B |
| `ss` | `sa` + `sb` simultaneously |
| `pa` | Push top of B onto A |
| `pb` | Push top of A onto B |
| `ra` | Rotate A upward (top → bottom) |
| `rb` | Rotate B upward |
| `rr` | `ra` + `rb` simultaneously |
| `rra` | Reverse rotate A (bottom → top) |
| `rrb` | Reverse rotate B |
| `rrr` | `rra` + `rrb` simultaneously |

---

## 📊 Performance Targets

| Stack Size | Max Operations |
|------------|---------------|
| 3 numbers  | ≤ 3 ops |
| 5 numbers  | ≤ 12 ops |
| 100 numbers | ≤ 700 ops (5 pts) |
| 500 numbers | ≤ 5000 ops (5 pts) |

---

## 🧮 Algorithm Overview

For small stacks (≤ 5): hardcoded optimal solutions.

For large stacks: **Turk Algorithm** (or similar chunk-based strategy):
1. Divide stack A into sorted chunks
2. Push elements to stack B in a smart order
3. Rotate smartly to minimize total moves
4. Push back to A in sorted order

---

## 🚀 Usage

```bash
git clone https://github.com/Houdaifa1/push_swap
cd push_swap
make

./push_swap 3 1 4 1 5 9 2 6
# Outputs list of operations

# Count operations:
./push_swap 42 7 -3 100 1 | wc -l

# Verify with checker:
ARG="4 67 3 87 23"; ./push_swap $ARG | ./checker $ARG
# → OK
```

---

## 🔧 Makefile

```bash
make        # Build push_swap
make clean  # Remove objects
make fclean # Full cleanup
make re     # Rebuild
```

---

<div align="center">
<i>Because sorting with two stacks and 11 operations is somehow more fun than just calling qsort.</i>
</div>
