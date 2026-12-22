<div align="center">

# Arjun K

**I attack AI systems to find out what protects them.**

MCA 2026 graduate · AI security and detection engineering · Kerala, India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-arjun--k047-0A66C2?style=flat-square)](https://www.linkedin.com/in/arjun-k047/)
[![Email](https://img.shields.io/badge/Email-arjunkharikumar%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:arjunkharikumar@gmail.com)
[![Certifications](https://img.shields.io/badge/Credly-certifications-FF6B00?style=flat-square&logo=credly&logoColor=white)](https://www.credly.com/users/arjun-k.e5fd472b)
![Open to work](https://img.shields.io/badge/Open%20to%20work-2EA043?style=flat-square)

</div>

## About

Most of my work follows one question: what happens when the data an AI system trusts has been tampered with? I build the system, attack it, measure what gets through, and publish the result, including the defenses that did not help.

I am looking for a role in **AI security**, **security engineering** or a **SOC**.

## What I found

- **Forged documents made a RAG system invent an answer in 71 of 90 attempts.** Sanitising and datamarking the documents did not stop it. [Results](https://github.com/arjun-k047/mnemosyne/blob/main/docs/results/poisoning-and-defenses-dev.md), one model, development set
- **A SIEM's default rules missed 5 of 11 attack tests.** I wrote 7 custom rules from what I learned. [Attack tests](https://github.com/arjun-k047/wazuh-detection-lab/blob/main/docs/attack-tests.md)
- **A Splunk rule tuned on replayed attacks caught 7 of 10 held-out samples, with no false alarms.** Then I ran the attacks live, with Microsoft Defender on and off. [Detections](https://github.com/arjun-k047/splunk-detection-lab#detections)

## Projects

| Project | What it does | Built with |
|---|---|---|
| **[Mnemosyne](https://github.com/arjun-k047/mnemosyne)** | Answers security questions from MITRE ATT&CK, CISA KEV and NVD with citations, and poisons its own sources to test the defenses | Python, PostgreSQL, BM25, Gemini |
| **[Charon](https://github.com/arjun-k047/charon)** | LLM agent that examines suspicious files and URLs, cites the tool behind every finding, and is tested with planted prompt injections | Python, MCP, FastAPI, Docker |
| **[Hermes](https://github.com/arjun-k047/hermes)** | Live terminal chat with end-to-end encryption (X25519 and ML-KEM). The server keeps a message only until it is delivered, and its access rules face more than 500 allowed, refused and hostile cases | Rust, Firebase, SQLite |
| **[Splunk detection lab](https://github.com/arjun-k047/splunk-detection-lab)** | Splunk on Google Cloud: 8 scheduled detections mapped to MITRE ATT&CK, tested with replayed and live attacks, and 6 incident reports | Splunk, SPL, Sysmon, Sigma, Google Cloud |
| **[Wazuh detection lab](https://github.com/arjun-k047/wazuh-detection-lab)** | SIEM lab on Google Cloud: 7 rules mapped to MITRE ATT&CK, their tests and 5 triage reports | Wazuh, Suricata, Google Cloud |
| **[Bone fracture detection](https://github.com/arjun-k047/bone-fracture-detection)** | MCA final-year project: YOLOv11 on wrist X-rays, peak mAP50 0.797. Not for clinical use | Python, YOLOv11, Flask |

## Open source

- **[microsoft/PyRIT](https://github.com/microsoft/PyRIT)**, Microsoft's AI red-teaming tool: merged pull request [#3392](https://github.com/microsoft/PyRIT/pull/3392)
- **[NVIDIA/garak](https://github.com/NVIDIA/garak)**, an LLM vulnerability scanner: reported bug [#2336](https://github.com/NVIDIA/garak/issues/2336), confirmed and since fixed

## Experience

- Internship at **SwiftSafe**, a cybersecurity company: RAG and security tooling in Python.

## Education, publication and certifications

- **MCA**, 2026, CGPA 8.49
- **Paper:** [*Latent Subspace Alignment in Large Audio-Language Models: A Unified Fusion Protocol*](https://www.ijrar.org/viewfull.php?&p_id=IJRAR26A2464), IJRAR, Vol. 13, Issue 1, February 2026. Co-authored
- **Certifications:** Fortinet NSE 1, 2 and 3, Fortinet FortiGate 7.6 Operator, Cisco Network Defense, Cisco Networking Basics

## Tools I work with

**Build:** Python, Rust, FastAPI, PostgreSQL, Firebase, Docker, GitHub Actions, Git, Linux<br>
**AI security:** prompt-injection testing, RAG poisoning, MCP<br>
**Detection:** Splunk (SPL), Sigma, Sysmon, Wazuh, Suricata, Wireshark, MITRE ATT&CK, Google Cloud
