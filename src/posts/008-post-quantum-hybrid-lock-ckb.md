---
# REQUIRED FIELDS
title: "Q-Day: A Worst-Case Analysis of Crypto Agility"
slug: "post-quantum-hybrid-lock-ckb"
permalink: /posts/{{ slug }}/
date: 2026-11-28
layout: layouts/post.njk

# STANDARD FIELDS
tags: ["post", "post-quantum", "cryptography", "lock-script", "haetae", "qr-uov", "rust", "testnet", "smart-contracts", "nervos", "ckb"]
author: "Jordan Mack"
id: "pq-hybrid-lock"  # Used for image folder: /assets/images/posts/pq-hybrid-lock/

# OPTIONAL FIELDS
# pinned: true  # Uncomment to pin post
# updated: 2026-11-27  # Only add when post is actually updated
post-image: "/assets/images/posts/pq-hybrid-lock/post-image.jpg"
---

Cryptography has a finite lifespan. [Merkle-Hellman](https://iacr.org/cryptodb/data/paper.php?pubkey=1739), [DES](https://www.eff.org/press/releases/eff-des-cracker-machine-brings-honesty-crypto-debate), [GGH](https://cims.nyu.edu/~regev/papers/gghattack.pdf), [SFLASH](https://eprint.iacr.org/2007/141), [MD5](https://www.win.tue.nl/hashclash/rogue-ca/), [A5/1](https://arstechnica.com/information-technology/2009/12/one-leg-of-gsm-encryption-cracked-cell-industry-unimpressed/), [RC4](https://www.cs.cornell.edu/people/egs/615/rc4_ksaproc.pdf), [SHA-1](https://security.googleblog.com/2017/02/announcing-first-sha1-collision.html), [Rainbow](https://eprint.iacr.org/2022/214), and [SIKE](https://www.quantamagazine.org/post-quantum-cryptography-scheme-is-cracked-on-a-laptop-20220824/) were all trusted, and all broken. This is normal. Now AI is speeding it up. Claude Mythos Preview [found a new attack on HAWK](https://www.anthropic.com/research/discovering-cryptographic-weaknesses), and the Ethereum Foundation [calls AI "a more urgent risk"](https://blog.ethereum.org/2026/11/23/pqai-0) than quantum computers.

![A timeline shows when well-known ciphers and algorithms were broken. Caesar broke around 850. Vigenère broke in 1863. Enigma broke in 1932. Merkle-Hellman broke in 1982. MD4 broke in 1995. DES broke in 1998. RSA-512 broke in 1999. RC4 broke in 2001. HFE broke in 2003. SHA-0 broke in 2004. GGH signatures broke in 2006. SFLASH broke in 2007. MD5 broke in 2008. A5/1 broke in 2009. Logjam broke 512-bit Diffie-Hellman in 2015. SHA-1 broke in 2017. Rainbow and SIKE both broke in 2022. HAWK was withdrawn in 2026 after a new attack.](/assets/images/posts/pq-hybrid-lock/breaks-timeline.svg)

Picture the worst case. A whole class of algorithms breaks at once. Call it Q-Day, whether quantum computers or AI get there first. Reports of drained wallets pour in. You can do nothing, because blockchains all need a hard fork to change their cryptography. You are powerless, waiting for others to save you.

CKB is the only blockchain that's different. The lock that controls your address is just a smart contract. Anyone can deploy a new one and move their funds to it, with no fork and no vote.

So let's run a drill. What can one person with an AI account do on Q-Day?

[[toc]]

## The Drill

The goal is simple: build a brand new lock, with signature schemes that no other blockchain uses, and prove it works on a live network.

We choose two post-quantum schemes from unrelated classes, **HAETAE-5** and **QR-UOV**, then let AI take over. In only **1 hour, 8 minutes, and 48 seconds**, it writes the lock, tests it, deploys it, and sends real transactions.

In about an hour, two brand new signature schemes are live on a public network.

We go one step further with formal verification of the lock's core rules, which takes another 2 hours and 18 minutes. A panel of different models then reviews the code and signs off.

## Why Two Signatures

Post-quantum math is young, and many schemes have already fallen. Our lock opens only when **both** signatures are valid.

![Post-quantum signature schemes are grouped by the family of math they use. 20 schemes are broken: GGH, NTRUSign, EagleSign, EHT, HAWK, SFLASH, HFE, Rainbow, GeMSS, HPPC, DME-Sign, 3WISE, VOX, RaCoSS, pqsigRM, FuLeeca, WalnutDSA, KAZ-Sign, Xifrat, and eMLE-Sig. 34 schemes are still standing. SLH-DSA is the standardized version of SPHINCS+. SHRINCS is hash-based. Our lock uses HAETAE from the lattice family and QR-UOV from the multivariate family.](/assets/images/posts/pq-hybrid-lock/signature-families.svg)

- **HAETAE-5** is a lattice scheme that won the Korean post-quantum competition (KpqC).
- **QR-UOV** is a multivariate scheme in round 3 of NIST's additional signature process.

If one family falls, the other still guards the funds.

## The Proof Is On-Chain

The lock is [deployed on the CKB testnet](https://explorer.ckbdev.com/tx/0x8ace5598c3db2a59b0e3a831b28f545e20549c26b36414e278b46cd53b5a211d?network=Testnet%20Archive), and the [source code](https://github.com/jordanmack/ckb-hybrid-pq-lock) is public. These transactions come from four test wallets:

| Example | Transaction | What It Shows |
|---|---|---|
| Basic Transfer | [`0x566b9adc…ebba8d`](https://explorer.ckbdev.com/tx/0x566b9adc9db439fa2e5d537602edf5d037709bf8c2c0fa0a4d6901bf56ebba8d?network=Testnet%20Archive) | Alice pays 500 CKB to Carol. |
| Basic Transfer | [`0xe9820479…5b5951`](https://explorer.ckbdev.com/tx/0xe9820479547277b4b2c7a4a880141d0c80c9b8e5194420c84c54cdaf0b5b5951?network=Testnet%20Archive) | Carol spends the cell she received from Alice. |
| Several Inputs, One Address | [`0x81597bd4…0ffcca`](https://explorer.ckbdev.com/tx/0x81597bd4ab0e70edd01818aa4eb15c1cd02268443be7852bea6f958f300ffcca?network=Testnet%20Archive) | Alice spends 3 cells with one pair of signatures. |
| Several Inputs, One Address | [`0x1b417dcb…8dbd1f`](https://explorer.ckbdev.com/tx/0x1b417dcb8ba297d816fdf8fb29611ee2882d79fd07a312c54f1fe95b6c8dbd1f?network=Testnet%20Archive) | Dave spends 3 cells with one pair of signatures. |
| Two Hybrid Addresses | [`0xa1486b2b…1d1bb9`](https://explorer.ckbdev.com/tx/0xa1486b2bbb9f908219f3c5fd06a7b876fb9e719fda741e6565d4cf5b521d1bb9?network=Testnet%20Archive) | Bob and Carol sign together. |
| Two Hybrid Addresses | [`0xc9788d7c…58c8b4`](https://explorer.ckbdev.com/tx/0xc9788d7c57087c4d383122346833150f6224f9bcae288f7cba9fd2bf0458c8b4?network=Testnet%20Archive) | Alice and Dave sign together. |
| Mixed with secp256k1 | [`0x85b47c2d…5c1b0e`](https://explorer.ckbdev.com/tx/0x85b47c2d981113250c788ffc693bc497b1a84e439cbe26134c8b5312725c1b0e?network=Testnet%20Archive) | Bob's hybrid input pays with a secp256k1 input. |
| Mixed with secp256k1 | [`0x2dbf0ddf…2731b3`](https://explorer.ckbdev.com/tx/0x2dbf0ddf7c1b806602356543a537b14e44ff15b414f658f0abca9da9ed2731b3?network=Testnet%20Archive) | The same mix in the other order, with Carol. |

Each spend has a transaction fee of less than a millionth of a dollar at the current exchange rate.

## This Is Only a Drill... For Now

The rate of AI discoveries is accelerating, and it's rewriting our understanding of math and computing. Some of our major pillars will fall.

This is just a test. We would not use this lock on real funds today. It exists to prove what is possible.

AI still makes mistakes. Human review matters for anything secure. However, the writing is on the wall.

AI is quickly becoming the normal way to write code. Soon it will write code better than any human, and the formality of human code review will eventually disappear entirely.

If a crisis arises, the power to act for yourself and stand apart becomes your strongest asset. Attackers want the biggest payout, so they naturally take aim at the majority. Using your own custom lock moves you out of their crosshairs.

Today, it's a drill. On Q-Day, it's how you save yourself.
