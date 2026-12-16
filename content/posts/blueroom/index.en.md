---
title: "Blue Room"
aliases: ["/posts/blue-room/"]
date: 2026-12-16T19:40:00+01:00
draft: false
author: "Koyphshi"
description: "a blockchain challenge i made about pedersen commitments and lattices"
ogImage: "og-image.png"
categories: ["Blockchain"]
tags: ["pedersen", "commitments", "lattice-reduction", "solidity", "evm", "ctf", "alphactf"]
math: true
toc:
  enable: true
  auto: true
code:
  copy: true
  maxShownLines: 50
---

a blockchain challenge i made about pedersen commitments and lattices

<!--more-->

{{< admonition type="info" title="Challenge Info" open="true" >}}
- **Event**: AlphaCTF 2k26
- **Challenge**: Blue Room
- **Category**: Blockchain
{{< /admonition >}}

if you want to try solving the challenge locally check : [koyphshii/commitment-schemes-lab](https://github.com/koyphshii/commitment-schemes-lab)

<img src="blue-room-banner.webp" alt="Blue Room challenge" width="457" />

NOTE : this challenge is about pedersen commitments, you can solve the challenge without knowing about them but reading https://rareskills.io/post/pedersen-commitment will help you alot 

## The idea

classical hash commitments bind the prover to a statement m by computing $H(m \parallel s) = c$ where $s$ is a random salting to protect guessable $m$

pedersen commitments work in a similar way except they use elliptic curves :

$$C = vG + sB$$

here $v$ is the statement and $s$ is the salt (blinding factor), $G$ and $B$ are 2 generator points from the same elliptic curve group. because they work on elliptic curves this gives them huge advantages like additive homomorphism (combining arbitrary number of commitments into one) or committing to an entire vector in a single curve point :

$$C = \sum_{i=0}^{n-1} v_i G_i$$

if you read formal zkSNARK literature (for example [ZKDL Camp notes on QAP & PCP](https://zkdl-camp.github.io/files/notes/9-qap-pcp.pdf)), you will see why commitments like this are a core building block. in formal proof systems like **PCP** (Probabilistically Checkable Proofs) and their SNARK extensions, namely **IOP** (Interactive Oracle Proofs, used in PLONK and STARKs) and **LPCP** (Linear PCPs, used in Groth16), the prover has to commit to an oracle (like a vector or polynomial $\pi$) *before* the verifier sends random queries $q_1, \dots, q_r$, so the prover stays bound to that oracle and cannot change it after seeing the queries. in real protocols you instantiate those oracles with cryptographic commitment schemes, and pedersen vector commitments in particular are widely used in IPA constructions like bulletproofs, which are really strong at proving that a secret value lies within a given range without revealing the value itself

all this talking is to show that pedersen commitments are important to motivate you, you wont need any of that to solve the challenge <img src="herta.webp" alt="herta" width="30" style="display:inline;vertical-align:middle;" />

## The Contracts

by reading `Setup.sol` :

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import {Point, Curve, Vault} from "./Vault.sol";
import {Challenge} from "./Challenge.sol";

contract Setup {
    Vault public vault;
    Challenge public challenge;

    constructor(uint256[8] memory w, uint64[8] memory v) payable {
        Point memory base = Point(1, 2);
        Point[8] memory G;
        Point memory C = Point(0, 0);

        for (uint256 i = 0; i < 8; i++) {
            G[i] = Curve.ecMul(base, w[i]);
            Point memory term = Curve.ecMul(G[i], uint256(v[i]));
            C = Curve.ecAdd(C, term);
        }

        vault = new Vault{value: msg.value}(G, C);
        challenge = new Challenge(v);
    }

    function isSolved() external view returns (bool) {
        return address(challenge).balance >= 80 ether;
    }
}
```

here `Setup` takes two arrays in its constructor: `uint256[8] w` and `uint64[8] v`, along with `msg.value` (100 ETH) to fund the vault :

1. it starts from `base = Point(1, 2)`, which is the standard generator point of the BN254 (`alt_bn128`) curve in Ethereum (used by the EVM precompiles `0x06` for `ecAdd` and `0x07` for `ecMul`)
2. it creates 8 generator points `G[i] = w[i] * base`
3. it computes a vector pedersen commitment `C = sum(v[i] * G[i])` to the honest vector `v`
4. it deploys `Vault` with `(G, C)` and `100 ether`, and deploys `Challenge` storing the honest vector `v` (whose 8 entries sum to only `16 ether`, as the challenge description hinted)

the goal is `isSolved()`: get at least `80 ether` into the `Challenge` contract.

now lets check `Vault.sol` :

```solidity
contract Vault {
    Point[8] public G;
    Point public C;
    bool public claimed;

    constructor(Point[8] memory _G, Point memory _C) payable {
        for (uint256 i = 0; i < 8; i++) {
            G[i] = _G[i];
        }
        C = _C;
    }

    function withdraw(uint64[8] calldata v, address payable recipient) external {
        require(!claimed, "already claimed");
        claimed = true;

        Point memory acc = Point(0, 0);
        uint256 total = 0;
        for (uint256 i = 0; i < 8; i++) {
            Point memory term = Curve.ecMul(G[i], uint256(v[i]));
            acc = Curve.ecAdd(acc, term);
            total += uint256(v[i]);
        }

        require(acc.x == C.x && acc.y == C.y, "invalid opening");

        uint256 payout = total > address(this).balance ? address(this).balance : total;
        (bool ok, ) = recipient.call{value: payout}("");
        require(ok, "transfer failed");
    }
}
```

look at what `withdraw` does :
- it can only be called **once** (`require(!claimed)`)
- it takes a vector `uint64[8] calldata v` and recomputes the commitment `acc = sum(v[i] * G[i])`
- it checks that `acc == C` (so `v` must be a valid opening of the commitment `C`)
- it sums all 8 elements into `total`, caps `payout` at `address(this).balance` (100 ETH), and sends `payout` to `recipient`

if we just read the honest vector `v` from `Challenge.getVector()` and call `withdraw`, `acc == C` passes, but `total` is only `16 ether`. the vault marks `claimed = true` and we lose.

so to solve this challenge, we have to **break the binding property** of this vector pedersen commitment: we need to find a *different* vector `v'` of type `uint64[8]` that opens to the exact same commitment `C`, while summing to at least `80 ether`.

## The Vulnerability

why is a pedersen commitment supposed to be computationally binding in the first place ?

because of the **Discrete Logarithm assumption**: nobody is supposed to know the discrete log relationship between the generator points $G_0, G_1, \dots, G_7$. in a secure implementation, you generate each $G_i$ independently using a "nothing-up-my-sleeve" hash-to-curve function so that no one knows any scalars $w_i$ such that $G_i = w_i \cdot \text{base}$.

now look back at how `Setup.sol` generated `G[i]` :

```solidity
constructor(uint256[8] memory w, uint64[8] memory v) payable {
    Point memory base = Point(1, 2);
    ...
    for (uint256 i = 0; i < 8; i++) {
        G[i] = Curve.ecMul(base, w[i]);
```

it literally passed the secret discrete logs `w[0..7]` straight into the constructor! just like in the `karim` challenge, **everything sent in an Ethereum transaction is public**, including constructor arguments appended to deployment bytecode. so by reading the deployment transaction of `Setup` in block 1, we recover the exact array `w`.

once you know `w`, the elliptic curve disappears completely. substitute $G_i = w_i \cdot \text{base}$ into the commitment equation :

$$C = \sum_{i=0}^{7} v_i G_i = \left(\sum_{i=0}^{7} v_i w_i \bmod Q\right) \cdot \text{base}$$

where $Q$ is the BN254 scalar field order (group order of `alt_bn128`):

$$Q = 21888242871839275222246405745257275088548364400416034343698204186575808495617$$

this means *any* vector $v'$ will produce the exact same curve point $C$ as long as :

$$\sum_{i=0}^{7} w_i v'_i \equiv \sum_{i=0}^{7} w_i v_i \pmod{Q}$$

if we write $v' = v + d$ (where $d$ is the shift vector we add to the honest vector $v$), this simplifies to a single modular linear equation :

$$\sum_{i=0}^{7} w_i d_i \equiv 0 \pmod{Q}$$

### Why a Naive Solution Fails (and Why We Need Lattices)

at first glance, solving $\sum_{i=0}^{7} w_i d_i \equiv 0 \pmod{Q}$ looks trivial: pick $d_1, \dots, d_7$ however you want, and set :

$$d_0 \equiv -w_0^{-1} \sum_{i=1}^{7} w_i d_i \pmod{Q}$$

the problem is the Solidity type check in `Vault.withdraw`:

```solidity
function withdraw(uint64[8] calldata v, address payable recipient) external
```

every single entry $v'_i$ must fit in a `uint64`, meaning :

$$0 \le v'_i \le 2^{64} - 1 \approx 18.44 \text{ ETH}$$

if you solve for $d_0 \bmod Q$ naively, $d_0$ will be a random ~254-bit integer, which completely overflows `uint64`. we need a solution $v' = v + d$ where **all 8 entries are small enough to fit inside `uint64`** AND their sum is at least `80 ether` (for example, around `12.5 ether` per slot so they sum to `100 ether` while sitting comfortably below the `18.44 ether` ceiling).

this is a textbook **lattice problem** <img src="saber.webp" alt="saber" width="34" style="display:inline;vertical-align:middle;" /> 

1. the set of all integer vectors $d \in \mathbb{Z}^8$ satisfying $\sum_{i=0}^{7} w_i d_i \equiv 0 \pmod{Q}$ forms an 8-dimensional lattice $\mathcal{L}$ spanned by the rows of the $8 \times 8$ basis matrix :

$$B = \begin{pmatrix} Q & 0 & 0 & \cdots & 0 \\ (-w_1 w_0^{-1} \bmod Q) & 1 & 0 & \cdots & 0 \\ (-w_2 w_0^{-1} \bmod Q) & 0 & 1 & \cdots & 0 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ (-w_7 w_0^{-1} \bmod Q) & 0 & 0 & \cdots & 1 \end{pmatrix}$$

every row of $B$ satisfies $\sum w_i d_i \equiv 0 \pmod Q$, so **any** integer linear combination of the rows also satisfies it.

2. the determinant of this lattice is $\det(\mathcal{L}) = Q \approx 2^{254}$. in dimension $n = 8$, the expected length of short vectors in $\mathcal{L}$ is on the order of :

$$Q^{1/8} \approx 2^{254 / 8} \approx 2^{31.75} \approx 3.6 \times 10^9 \text{ wei}$$

compare that to `1 ETH` $= 10^{18}$ wei: the short lattice vectors are **tiny** (less than `0.00000001 ETH` per coordinate!).

3. so instead of looking for a short vector near zero, we solve a **Closest Vector Problem (CVP)** :
   - pick a target vector $t$ right in the sweet spot of `uint64`, like $t = (12.5\text{ ETH}, \dots, 12.5\text{ ETH})$ (which sums to `100 ETH`)
   - compute the desired shift $\Delta_{\text{target}} = t - v$
   - run **LLL** on $B$ to get a short, nearly orthogonal basis
   - run **Babai's Nearest Plane algorithm** to find a lattice vector $d \in \mathcal{L}$ closest to $\Delta_{\text{target}}$

because the reduced basis vectors are only $\sim 2^{32}$ wei long, Babai finds a valid shift $d$ that lands within a tiny fraction of a gwei of our target $t$. then $v' = v + d$ has:
- every entry $v'_i \approx 12.5\text{ ETH} \in [0, 2^{64} - 1]$ (valid `uint64`)
- $\sum v'_i \approx 100\text{ ETH} \ge 80\text{ ETH}$
- $\sum w_i v'_i \equiv \sum w_i v_i \pmod{Q}$, so `Vault` computes the exact same point `C` and drains all `100 ETH` into `Challenge`!

## Interacting with the Challenge

just like `karim`, we start by spawning a fresh private chain instance for `blue room` :

![Spawning blue room instance](blue-room-spawn.webp)

next we inspect block 1 to grab the deployment transaction of `Setup` :

![Block 1 deployment transaction](blue-room-block1.webp)

since `Setup`'s constructor takes `(uint256[8] w, uint64[8] v)`, Solidity ABI-encodes those 16 fixed-size values into the last `16 * 32 = 512` bytes (`1024` hex chars) of the deployment transaction's `input`. splitting the last 1024 hex characters into 64-character words directly leaks both `w[0..7]` and `v[0..7]` :

![Leaked constructor weights w and vector v in calldata](blue-room-calldata.webp)

we can also confirm the honest vector `v` directly from `Challenge.getVector()` (8 entries summing to `16 ETH`) :

![Honest vector summing to 16 ETH](blue-room-vector.webp)

## Running the Exploit

now we put everything together in a short Python script (`solve.py` from [koyphshii/commitment-schemes-lab](https://github.com/koyphshii/commitment-schemes-lab)):

1. parse the last 512 bytes of block 1's deployment calldata to recover `w[0..7]` and `v[0..7]`
2. build the $8 \times 8$ lattice basis for $\{ d \in \mathbb{Z}^8 : \sum w_i d_i \equiv 0 \pmod{Q} \}$
3. reduce the basis with **LLL** and run **Babai's Nearest Plane** against target shift $\Delta_{\text{target}} = (12.5\text{ ETH}, \dots, 12.5\text{ ETH}) - v$
4. call `Vault.withdraw(v', challenge)` to drain all `100 ETH` into `Challenge`

```python
def forge_opening(w, v, target_per_slot=12_500_000_000_000_000_000):
    n = len(w)
    inv_w0 = pow(w[0], -1, Q)

    # Basis for { d in Z^8 : sum(w_i * d_i) == 0 (mod Q) }
    basis = [[0] * n for _ in range(n)]
    basis[0][0] = Q
    for i in range(1, n):
        basis[i][0] = (-w[i] * inv_w0) % Q
        basis[i][i] = 1

    reduced = lll_reduce(basis)

    delta_target = [target_per_slot - vi for vi in v]
    d = babai_nearest_plane(reduced, delta_target)
    v_forged = [vi + di for vi, di in zip(v, d)]

    assert sum(wi * vi for wi, vi in zip(w, v_forged)) % Q == sum(wi * vi for wi, vi in zip(w, v)) % Q
    assert all(0 <= x <= (1 << 64) - 1 for x in v_forged)
    return v_forged
```

running `solve.py` and claiming the flag from the launcher :

![Running LLL + Babai solver and claiming the flag](blue-room-solve-flag.webp)

## How to Fix It

never derive Pedersen commitment generators `G[i]` from known scalar multiples `w[i] * base`, especially on-chain where constructor calldata is public forever. instead, generate each `G[i]` independently using a hash-to-curve construction (for example `hashToCurve("alphactf-vault-gen-" || i)`) so that nobody knows any non-trivial discrete log relation between the generators.
