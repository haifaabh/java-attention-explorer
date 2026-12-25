# Java attention explorer

A small exercise after Lecture 1 of Stanford CME295 (Transformers & LLMs).

## What I did
1. Coded self-attention from scratch in PyTorch.
2. Visualized CodeBERT attention on a small Java method.
3. Renamed the variables (`a`, `b` → `x`, `y`) and compared.

## What I found
- Layer 0, head 0: tokens mostly attend to the few tokens before them.
- Layer 2, head 4: in `return a + b`, the variables `a` and `b` attend to their own declarations (the function parameters).
- After renaming: with `x` and `y`, the same head kept the links strong. The values moved a little, so in this case the head did not depend on the letters.

| Attention to the declaration | `a`, `b` | `x`, `y` |
|---|---|---|
| 1st variable | 0.96 | 0.98 |
| 2nd variable | 0.93 | 0.85 |

## Limits
This is a small exercise to experiment with self-attention, so no general conclusions should be drawn.
- I tested only one tiny method and one renaming.
- I picked the head because it scored best on that same example.
- Attention weights alone don't show that the model understands the code.

## How to run
Open the notebooks in Google Colab and run the cells in order.
