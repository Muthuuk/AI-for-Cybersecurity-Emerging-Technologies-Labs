# AI for Cybersecurity: Emerging Technologies Labs

[![Test notebooks](https://github.com/Muthuuk/AI-for-Cybersecurity-Emerging-Technologies-Labs/actions/workflows/test-notebooks.yml/badge.svg)](https://github.com/Muthuuk/AI-for-Cybersecurity-Emerging-Technologies-Labs/actions/workflows/test-notebooks.yml)
![Licence](https://img.shields.io/badge/licence-MIT-green)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Muthuuk/AI-for-Cybersecurity-Emerging-Technologies-Labs/blob/main/START-HERE.ipynb)

Hands-on Python laboratories that run in Google Colab, one for each chapter of

**Ramachandran, M. *Guide to AI for Cybersecurity: Emerging Technologies, Ethics, and Societal Impact*. Springer.** ([book page](https://link.springer.com/book/10.1007/978-3-032-25874-8))

They extend the [interactive online course](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/), which covers the concepts through narrated lessons, animations, scenarios and quizzes. The labs let students run, inspect, change and evaluate working AI security applications. Lab menu: https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies-Labs/

The companion volume, *Principles, Frameworks, and Practical Implementation*, has its own labs at https://muthuuk.github.io/AI-for-Cybersecurity-Labs/.

## How to use the labs

1. **Sign in to Google.** Open [accounts.google.com](https://accounts.google.com) and sign in (a free Google account is enough). Colab will not run code until you are signed in.
2. **Open the notebook in Colab.** Click a chapter's **Open in Colab** button in the table below, or use the [lab menu](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies-Labs/).
3. **Allow it to run.** The first time you run a cell, Colab shows *"Warning: This notebook was not authored by Google."* This appears for every notebook opened from GitHub. Click **Run anyway**. The labs only read public or made-up data and never ask for your passwords or files.
4. **Run each code cell in order, from the top.** Click the round **▶ play button** at the left of a code cell, or click inside it and press **Shift + Enter**. Wait for the result to appear before you run the next cell, and read the text above each cell first. To run everything at once, use **Runtime > Run all**.
5. **Keep your work.** Use **File > Save a copy in Drive** before you change anything; otherwise your changes are lost when you close the tab.

**If something goes wrong:** use **Runtime > Restart session**, then run the cells again from the top. Most errors come from running a cell before the ones above it.

New to Colab? Start with [START-HERE.ipynb](https://colab.research.google.com/github/Muthuuk/AI-for-Cybersecurity-Emerging-Technologies-Labs/blob/main/START-HERE.ipynb), a five-minute practice notebook.

## The labs

Labs are being added chapter by chapter, in order.

| Ch | Chapter (online lessons) | Lab | Open |
|---|---|---|---|
| 1 | [AI-Driven Secure IoT Application Development](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch01/) | Shrink an IoT attack detector to fit a device (quantization, pruning, distillation), choose device, gateway or cloud, federated learning with differential privacy, and device life-cycle checks | [![Open lab in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Muthuuk/AI-for-Cybersecurity-Emerging-Technologies-Labs/blob/main/Chapter-01/ch01_iot_security_lab.ipynb) [Challenge](https://colab.research.google.com/github/Muthuuk/AI-for-Cybersecurity-Emerging-Technologies-Labs/blob/main/Chapter-01/ch01_student_challenge.ipynb) |
| 2 | [AI and Blockchain Integration for Cybersecurity](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch02/) | A tamper-evident ledger for model provenance, Byzantine Fault Tolerance (n ≥ 3f+1), blockchain-coordinated federated learning with a poisoned hospital, two-tier threat sharing with reputation, and smart-contract reentrancy with four AI detection methods | [![Open lab in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Muthuuk/AI-for-Cybersecurity-Emerging-Technologies-Labs/blob/main/Chapter-02/ch02_blockchain_ai_lab.ipynb) [Challenge](https://colab.research.google.com/github/Muthuuk/AI-for-Cybersecurity-Emerging-Technologies-Labs/blob/main/Chapter-02/ch02_student_challenge.ipynb) |
| 3 | [Future of AI Cybersecurity: Quantum Computing and Beyond](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch03/) | Shor's recipe on a toy RSA key, a Grover simulation, harvest-now-decrypt-later risk, a toy lattice scheme and a real hybrid ML-KEM key, crypto-agility, a timing side-channel, five-layer AI protection and a spiking-neuron detector | [![Open lab in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Muthuuk/AI-for-Cybersecurity-Emerging-Technologies-Labs/blob/main/Chapter-03/ch03_quantum_ready_lab.ipynb) [Challenge](https://colab.research.google.com/github/Muthuuk/AI-for-Cybersecurity-Emerging-Technologies-Labs/blob/main/Chapter-03/ch03_student_challenge.ipynb) |
| 4 | [AI Ethics in Cybersecurity: Accountability, Trust and Human Oversight](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch04/) | An insider-threat detector tested against the four pillars, ethics by design, an accountability audit, a four-dimension trust scorecard, human in/on/out of the loop, and rubber-stamping versus real oversight | [![Open lab in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Muthuuk/AI-for-Cybersecurity-Emerging-Technologies-Labs/blob/main/Chapter-04/ch04_ethics_oversight_lab.ipynb) [Challenge](https://colab.research.google.com/github/Muthuuk/AI-for-Cybersecurity-Emerging-Technologies-Labs/blob/main/Chapter-04/ch04_student_challenge.ipynb) |
| 5 | [Project Leadership, Management, and Society for AI in Cybersecurity](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch05/) |  | Coming soon |
| 6 | [Fairness and Poison Attack Detection in AI for Cybersecurity](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch06/) |  | Coming soon |
| 7 | [Global Governance and Collaborative Strategies for AI Cybersecurity](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch07/) |  | Coming soon |
| 8 | [Prompt Engineering for Secure AI in Cyber Defense](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch08/) |  | Coming soon |
| 9 | [Neurosymbolic AI for Cybersecurity](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch09/) |  | Coming soon |
| 10 | [AI Defensive Strategies: Training, Hardening, and Operational Security](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch10/) |  | Coming soon |
| 11 | [AI Model Forensics, Regulatory Compliance, and Security Governance](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch11/) |  | Coming soon |
| 12 | [Designing Resilient Applications with AI-Driven Security](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch12/) |  | Coming soon |
| 13 | [Applications of Generative AI for Tackling Cyberbullying](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch13/) |  | Coming soon |
| 14 | [Tackling Money Laundering with Generative AI](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch14/) |  | Coming soon |
| 15 | [Tackling Ransomware with Generative AI](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch15/) |  | Coming soon |
| 16 | [AI for Cybersecurity and Resilience](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch16/) |  | Coming soon |
| 17 | [Tackling Social Engineering with Artificial and Generative Intelligence](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch17/) |  | Coming soon |
| 18 | [Tackling Cybersecurity in the Age of Superintelligence](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch18/) |  | Coming soon |
| 19 | [AI for Cybersecurity in MCPs and AI Agents](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch19/) |  | Coming soon |
| 20 | [AI for Cybersecurity in Identity and Access Management](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch20/) |  | Coming soon |
| 21 | [AI Cybersecurity for Tackling LLM Security](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch21/) |  | Coming soon |
| 22 | [AI-Powered Security Operations and Automation](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch22/) |  | Coming soon |
| 23 | [AI for Social Responsibility in Cybersecurity and Societal Applications](https://muthuuk.github.io/AI-for-Cybersecurity-Emerging-Technologies/ch23/) |  | Coming soon |

Each chapter folder contains:

* a **worked lab** notebook, which explains and runs a complete application step by step;
* a **student challenge** notebook, with tasks to modify and extend the application, self-checks and questions;
* any small data files the lab needs, with their source and licence.

## For lecturers

The labs are mapped to the book's chapters and to the exercises in the book's instructor manual, so they can be used for practical sessions, independent study or coursework. Each worked lab takes about 90 minutes and each challenge 60 to 90 minutes.

**Instructor solutions** (worked answers to every challenge, expected outputs and a marking guide) are available to lecturers at adopting institutions. Please email muthu.ramachandran@forti5.tech from your institutional address.

## Safe and responsible use

All attack examples in these labs use harmless, made-up text or deliberately simplified models. Nothing in the labs is working malware or targets real systems. Please use what you learn only on systems you own or have written permission to test.

## Citation

If you use these labs in teaching or research, please cite the book and this repository (see `CITATION.cff`).

## Licence

Code and notebooks: MIT licence (see `LICENSE`). Data files keep their own licences, listed in each chapter's `data/README.md`.

Maintainer: Prof Muthu Ramachandran, Forti5 Technologies Ltd and CAIDS, University of South Africa ([ORCID 0000-0002-5303-3100](https://orcid.org/0000-0002-5303-3100)).
