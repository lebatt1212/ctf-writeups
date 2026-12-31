# CTF Writeups & Security Lab Notes

Structured writeups, solve scripts, and post-mortems across **Web Exploitation**, **Reverse Engineering**, **Digital Forensics**, **Cryptography**, and **Binary Exploitation**.

> All solutions documented here are strictly for **authorized CTF competitions, lab environments, and educational research**.

---

## Index

| Event / Platform | Challenge | Category | Difficulty | Key Technique | Writeup |
| :--- | :--- | :--- | :---: | :--- | :---: |
| *—* | *First writeup coming soon* | `—` | `—` | `—` | `—` |

---

## Repository Structure

```text
ctf-writeups/
├── web/                  # SQLi, XSS, SSRF, auth bypass, deserialization
├── reverse-engineering/  # Static/dynamic analysis, ELF/PE, unpacking
├── forensics/            # PCAPs, memory dumps, stego, log analysis
├── crypto/               # Classical, RSA, AES, lattice & PRNG breaks
├── pwn/                  # Stack/heap exploitation, ROP, format strings
├── misc/                 # OSINT, scripting, jail escapes, RF
├── templates/
│   └── WRITEUP_TEMPLATE.md
├── .gitignore
└── README.md
```

---

## Adding a New Writeup

1. Copy [`templates/WRITEUP_TEMPLATE.md`](templates/WRITEUP_TEMPLATE.md) into the matching category folder:
   ```text
   <category>/<year>-<event>/<challenge-name>/README.md
   ```
2. Keep solve scripts alongside the writeup (`solve.py`, `exploit.sh`, etc.).
3. Add a row to the **Index** table above.
4. Never commit raw challenge binaries, large PCAPs, API keys, or live credentials.

---

## Connect

- **GitHub:** [@lebatt1212](https://github.com/lebatt1212)
- **Portfolio:** [lebatt1212.github.io](https://lebatt1212.github.io)
- **LinkedIn:** [linkedin.com/in/lebate](https://www.linkedin.com/in/lebate/)
