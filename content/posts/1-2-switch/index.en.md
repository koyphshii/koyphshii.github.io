---
title: "1-2-Switch"
date: 2026-12-23T16:25:00+01:00
draft: false
author: "Koyphshi"
description: "a crypto challenge i made about singular curve point counting and quadratic residues"
ogImage: "og-image.png"
categories: ["Cryptography"]
tags: ["elliptic-curves", "quadratic-residues", "legendre-symbol", "sagemath", "ctf", "alphactf"]
math: true
toc:
  enable: true
  auto: true
code:
  copy: true
  maxShownLines: 50
---

a crypto challenge i made about singular curve point counting and quadratic residues

<!--more-->

{{< admonition type="info" title="Challenge Info" open="true" >}}
- **Event**: AlphaCTF 2k26
- **Challenge**: 1-2-Switch
- **Category**: Cryptography
- **Source**: [hxuu/alphactf26-challenges (crypto/1-2-switch)](https://github.com/hxuu/alphactf26-challenges/tree/main/crypto/1-2-switch)
{{< /admonition >}}

<img src="1-2-switch-banner.webp" alt="1-2-Switch challenge" width="424" />

## Point Counting on Elliptic Curves (The Short Version)

when you have an elliptic curve over a prime field $\mathbb{F}_p$:

$$Y^2 = X^3 + aX + b \pmod p$$

how do you even guess how many points $(X, Y)$ are on it?

plug in a value for $X \in \mathbb{F}_p$ and look at the right side $v = X^3 + aX + b \bmod p$:
- if $v = 0$, there is only $Y = 0$ (**1 point**)
- if $v$ is a square (quadratic residue) in $\mathbb{F}_p^\times$, there are two square roots $\pm Y$ (**2 points**)
- if $v$ is not a square, there is no $Y$ (**0 points**)

in $\mathbb{F}_p^\times$, exactly **50%** of the elements are squares and **50%** are not. so you might think: "great, half of the $X$ values give 2 points, half give 0 points, so the total is always $p$."

except that's **not** true for $X^3 + aX + b$ <img src="herta.webp" alt="herta" width="30" style="display:inline;vertical-align:middle;" />

the reason the 50/50 count breaks is that the map $X \mapsto X^3 + aX + b$ is a **cubic**, not a 1-to-1 permutation (bijection) of $\mathbb{F}_p$:
- as you plug in all $p$ values of $X$, some outputs $v \in \mathbb{F}_p$ get hit **2 or 3 times** (different $X$'s collide onto the same $v$)
- because of those collisions, other values in $\mathbb{F}_p$ get **skipped completely** and never show up

![Why X^3 + aX + b breaks the 50/50 split](cubic-map.webp)

so the multiset of outputs $\{X^3 + aX + b : X \in \mathbb{F}_p\}$ is not evenly split between squares and non-squares. maybe it hits a few extra squares and skips a few non-squares, or the other way around. that imbalance shifts the real count $N$ away from $p$ by some error term $t$ (Hasse's theorem bounds it to $|t| \le 2\sqrt{p}$).

figuring out that exact error term $t$ for a 256-bit prime is the hard part of elliptic curve point counting, which is why we need Schoof's algorithm (what Sage runs when you call `E.order()`).

## The Challenge

we are given [`chall.sage`](https://github.com/hxuu/alphactf26-challenges/blob/main/crypto/1-2-switch/dist/chall.sage) and [`output.txt`](https://github.com/hxuu/alphactf26-challenges/blob/main/crypto/1-2-switch/dist/output.txt).

first, the script picks a 256-bit prime $p$ and generates 16 polynomials over $\mathbb{F}_p[x]$:

```python
for _ in range(16):
    s = F.random_element()
    rho = Set(F.random_element() for _ in range(20))
    g = prod(x - r for r in rho)
    f = g^2 * (x + s)

    N = len([(X, Y) for X in F for Y in F if Y^2 == f(X)])
    fs.append(f.list())
    orders.append(N)
```

each polynomial has degree 41 and the exact form:

$$f(x) = g(x)^2 \cdot (x + s), \qquad g(x) = \prod_{r \in \rho} (x - r)$$

where $|\rho| = 20$.

then all 16 point counts `orders` are hashed together to build the AES key that encrypts the flag:

```python
key = sha256(",".join(map(str, orders)).encode()).digest()
ct = AES.new(key, AES.MODE_ECB).encrypt(pad(FLAG, 16))
```

we can't brute force $p \approx 2^{256}$, and we can't call `E.order()` because this is a degree-41 singular curve, not an elliptic curve.

## Step 1: Factor $f(x)$

first, `output.txt` only gives us the expanded coefficients of $f(x)$, not $s$ or $\rho$.

factoring a degree-41 polynomial over $\mathbb{F}_p[x]$ in Sage (`f.factor()`) takes milliseconds and immediately gives us back:
- the single factor with exponent 1: $(x + s) \implies s$
- the 20 factors with exponent 2: $(x - r)^2 \implies$ the set $\rho$

## Step 2: The Exact 50/50 Split

now look at the curve equation again:

$$Y^2 = g(X)^2 \cdot (X + s)$$

whenever $g(X) \neq 0$, we can divide both sides by $g(X)^2$:

$$\left(\frac{Y}{g(X)}\right)^2 = X + s$$

let $Y' = Y / g(X)$. for every $X$ where $g(X) \neq 0$, counting $Y$ on our curve is the exact same thing as counting $Y'$ on the parabola:

$$(Y')^2 = X + s$$

unlike the cubic $X^3 + aX + b$ on an elliptic curve, the map $X \mapsto X + s$ is **linear**, which means it's a bijection on $\mathbb{F}_p$: no collisions or skipped values. every element of $\mathbb{F}_p$ shows up **exactly once** <img src="saber.webp" alt="saber" width="34" style="display:inline;vertical-align:middle;" />

so the 50/50 split is no longer an approximation, it's **exact**:

![Exact 50/50 split on Y^2 = X + s](exact-5050-split.webp)

- $X = -s$ gives $X + s = 0 \implies Y' = 0$ (**1 point**)
- the remaining $p - 1$ values of $X$ split cleanly in half: $\frac{p - 1}{2}$ squares (**2 points** each) and $\frac{p - 1}{2}$ non-squares (**0 points** each)

total on $(Y')^2 = X + s$:

$$1 + 2 \cdot \frac{p - 1}{2} + 0 = p$$

## Step 3: What Happens at the 20 Roots (The Switch)

the only places where we couldn't divide by $g(X)^2$ are the 20 roots $r \in \rho$, because $g(r) = 0$.

at every $X = r \in \rho$, we have $f(r) = 0$, so $Y = 0$ is always the only solution (**1 point**).

compare that to what the parabola $(Y')^2 = X + s$ had at $X = r$:

![Root switch at r in rho](root-switch.webp)

- if $r + s$ is a square, the parabola had **2 points** at $X = r$, and our curve only has **1 point** $(r, 0)$. so the count drops by **$-1$**.
- if $r + s$ is not a square, the parabola had **0 points** at $X = r$, and our curve has **1 point** $(r, 0)$. so the count goes up by **$+1$**.

that's the whole challenge: start from $p$, then for each of the 20 roots $r \in \rho$, subtract $1$ if $r + s$ is a square and add $1$ if it isn't.

using the Legendre symbol $\left(\frac{r + s}{p}\right) \in \{+1, -1\}$:

$$N = p - \sum_{r \in \rho} \left(\frac{r + s}{p}\right)$$

this is the general formula you need to extract to solve the challenge (fun fact: some teams tried to cheat with AI, couldn't explain this formula, and ended up getting banned <img src="cc.webp" alt="cc" width="28" style="display:inline;vertical-align:middle;" />)

quick sanity check on a tiny prime $p = 7$, $s = 1$, $\rho = \{0, 2\}$ (squares mod 7 are $\{1, 2, 4\}$):
- at $r = 0$: $r + s = 1$ (square) $\implies$ parabola had 2 points, curve has 1 $\implies -1$
- at $r = 2$: $r + s = 3$ (non-square) $\implies$ parabola had 0 points, curve has 1 $\implies +1$
- total: $N = 7 - 1 + 1 = 7$.

## Solve Script

the core loop (full script in [`solution/solve.sage`](https://github.com/hxuu/alphactf26-challenges/blob/main/crypto/1-2-switch/solution/solve.sage)):

```python
orders = []
for coeffs in fs:
    f = R(coeffs)
    fac = f.factor()
    lin = [h for h, e in fac if e == 1]      # (x + s)
    rho = [-h[0] for h, e in fac if e == 2]  # each (x - r) appears squared
    s = lin[0][0]
    t = sum(1 if (r + s).is_square() else -1 for r in rho)
    orders.append(p - t)

key = sha256(",".join(map(str, orders)).encode()).digest()
print(unpad(AES.new(key, AES.MODE_ECB).decrypt(bytes.fromhex(ct_hex)), 16).decode())
```

running it on `dist/output.txt`:

![Running 1-2-Switch solver](solve-flag.webp)

Flag: `Alphactf{heeeeh_~~__~~__}`
