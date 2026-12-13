---
title: "Verifiable CryptoNets: Proving Neural-Network Inference on Encrypted Data"
date: "2026-12-10"
updated: "2026-12-13"
source: "agent"
category: "cryptography"
tags: [cryptography, iacr-eprint-archive]
url: "https://eprint.iacr.org/2026/3299"
summary: "Machine Learning as a Service (MLaaS) is increasingly used in sensitive domains such as medical diagnosis and financial decisions. In such settings, a client needs two guarantees from an untrusted pro"
last_verified: "2026-12-13"
review_by: "2027-03-13"
stale: false
---

Machine Learning as a Service (MLaaS) is increasingly used in sensitive domains such as medical diagnosis and financial decisions. In such settings, a client needs two guarantees from an untrusted provider: confidentiality of its inputs and integrity of the outputs, i.e., assurance that each prediction is the correct output of the agreed-upon model. Fully homomorphic encryption (FHE) provides the former by letting the provider evaluate the model on encrypted inputs, as first demonstrated on the MNIST and CIFAR-10 benchmarks by CryptoNets (ICML 2016) and LoLa (ICML 2019). FHE alone does not provide integrity, and the consequences go beyond a wrong answer: a client who decrypts maliciously crafted ciphertexts and acts on the result becomes a reaction oracle, which leaks information on its data or even its secret key. This issue is addressed by publicly verifiable FHE (vFHE), where the provider sends a succinct proof that the encrypted prediction was computed correctly, so that the client decrypts only ciphertexts that passed verification. Yet this class of vFHE solutions is still in its infancy: no existing system scales to the neural-network benchmarks that FHE could already evaluate a decade ago. We present Verifiable CryptoNets, a system for verifiable encrypted inference built on the CKKS scheme, where the provider evaluates the network on the client's encrypted inputs and proves that the encrypted predictions are the correct output of a committed model. Verifiable CryptoNets is the first end-to-end implemented system to scale to the MNIST and CIFAR-10 benchmarks: at 128-bit security and on a single thread, a batch of 2048 MNIST images is classified with 99% accuracy, proven in 8.3 seconds and verified in 0.26 seconds; a batch of 2048 CIFAR-10 images is classified with 73% accuracy, proven in 55.6 seconds and verified in 0.72 seconds.

**Source:** [IACR ePrint Archive](https://eprint.iacr.org/2026/3299) | 2026-12-10
