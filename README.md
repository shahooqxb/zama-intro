# ================================
# FILE: README.md
# ================================

# zama-intro

This repository provides a simple introduction to **Zama**, **Fully Homomorphic Encryption (FHE)**, and how encrypted computation works.  
It also includes a runnable example in Python and a reference Solidity contract.

---

## 🔐 What is Zama?

Zama builds open-source tools for **Fully Homomorphic Encryption (FHE)** — encryption that allows computations on encrypted data without decrypting it.

Zama’s major projects include:

- **Concrete Framework** (FHE SDKs)
- **Concrete ML** (encrypted machine learning)
- **fhEVM** (Encrypted Ethereum Virtual Machine)
- **FHE VM / FHEmulator**

---

## 📁 Repository Structure

```
zama-intro/
├─ README.md
├─ LICENSE
├─ .gitignore
├─ docs/
│  └─ quickstart.md
├─ examples/
│  ├─ README.md
│  └─ hello_fhe.py
└─ solidity/
   ├─ README.md
   └─ ExampleContract.sol
```

---

## ▶ Run the Example (Simulator)

```
cd examples
python3 hello_fhe.py
```

This runs a small simulation of encrypted computation.

---

## 🔗 Useful Links

- https://www.zama.ai  
- https://docs.zama.ai  
- https://github.com/zama-ai  

---

# ================================
# FILE: LICENSE
# ================================
MIT License

Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the “Software”), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

(The rest of standard MIT license text can be inserted here.)

---

# ================================
# FILE: .gitignore
# ================================
node_modules/
dist/
build/

__pycache__/
*.pyc
.env

artifacts/
cache/

.DS_Store
.vscode/

---

# ================================
# FILE: docs/quickstart.md
# ================================

# Quickstart — zama-intro

## Requirements
- Python 3.8+

## Run Example
```
cd examples
python3 hello_fhe.py
```

You will see:
- plaintext computation  
- simulated encrypted computation  

To try real FHE, install Zama's Concrete packages from:  
https://docs.zama.ai

---

# ================================
# FILE: examples/README.md
# ================================

# Examples

This folder contains a tiny demonstration of encrypted computation using a simulator fallback.

Run:
```
python3 hello_fhe.py
```

---

# ================================
# FILE: examples/hello_fhe.py
# ================================

#!/usr/bin/env python3

"""
hello_fhe.py — educational FHE concept demo using a simple simulation.
"""

class SimpleCiphertext:
    def __init__(self, masked_value: int, mask: int):
        self.masked = masked_value
        self.mask = mask

    def reveal(self, secret_mask: int) -> int:
        if secret_mask != self.mask:
            raise ValueError("Incorrect mask")
        return self.masked - self.mask

def simple_encrypt(plaintext: int) -> SimpleCiphertext:
    mask = (plaintext * 0x9E3779B1) & 0xFFFFFFFF
    masked = plaintext + mask
    return SimpleCiphertext(masked, mask)

def simple_add(a: SimpleCiphertext, b: SimpleCiphertext) -> SimpleCiphertext:
    if a.mask != b.mask:
        new_mask = (a.mask ^ b.mask) & 0xFFFFFFFF
        new_val = (a.masked - a.mask) + (b.masked - b.mask) + new_mask
        return SimpleCiphertext(new_val, new_mask)
    return SimpleCiphertext(a.masked + b.masked - a.mask, a.mask)

def simple_mul(a: SimpleCiphertext, b: SimpleCiphertext) -> SimpleCiphertext:
    pa = a.masked - a.mask
    pb = b.masked - b.mask
    return simple_encrypt(pa * pb)

def main():
    print("\n=== ZAMA / FHE INTRO — SIMULATED EXAMPLE ===\n")

    a, b = 6, 7
    print("Plaintext:")
    print("  a =", a, " b =", b)
    print("  add =", a + b)
    print("  mul =", a * b)

    print("\nSimulated Encryption...")
    ct_a = simple_encrypt(a)
    ct_b = simple_encrypt(b)

    ct_sum = simple_add(ct_a, ct_b)
    ct_prod = simple_mul(ct_a, ct_b)

    print("\nRevealed results:")
    print("  encrypted add =", ct_sum.reveal(ct_sum.mask))
    print("  encrypted mul =", ct_prod.reveal(ct_prod.mask))
    print("\nDone.\n")

if __name__ == "__main__":
    main()

---

# ================================
# FILE: solidity/README.md
# ================================

# Solidity Example

This folder contains a simple Solidity contract.  
Note: fhEVM (Zama's encrypted EVM) is required for **encrypted** execution.

---

# ================================
# FILE: solidity/ExampleContract.sol
# ================================

/*
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.17;

contract ExampleCounter {
    uint256 public counter;
    address public owner;

    event Increment(address indexed who, uint256 newValue);

    constructor() {
        owner = msg.sender;
        counter = 0;
    }

    function increment() external {
        counter += 1;
        emit Increment(msg.sender, counter);
    }

    function set(uint256 v) external {
        require(msg.sender == owner, "only owner");
        counter = v;
    }
}
*/


