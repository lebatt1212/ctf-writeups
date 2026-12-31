# `<Challenge Name>`

| Field | Value |
| :--- | :--- |
| **Event / Platform** | `<CTF Name / HTB / THM>` |
| **Category** | `<Web / Rev / Forensics / Crypto / Pwn / Misc>` |
| **Difficulty** | `<Easy / Medium / Hard>` |
| **Points / Solves** | `<e.g. 300 pts / 42 solves>` |
| **Tools Used** | `<e.g. python, pwntools, ghidra, wireshark, burp>` |

---

## 1. Challenge Summary

Brief description of the target, rules, and objective.

## 2. Reconnaissance & Initial Analysis

What stood out first (endpoints, headers, binary protections, strings, file types, packets).

```bash
# Example recon commands
file target
checksec --file=target
```

## 3. Vulnerability / Core Insight

Explain the bug, weakness, or cryptographic flaw in plain technical terms.

## 4. Exploitation / Solve Script

```python
#!/usr/bin/env python3
"""Solve script for <Challenge Name>."""

def main() -> None:
    pass

if __name__ == "__main__":
    main()
```

## 5. Result

```text
CTF{example_flag_redacted_if_active}
```

## 6. Key Takeaway & Remediation

- **Lesson learned:** `<What to recognize faster next time>`
- **How to fix it in production:** `<Concrete defense or patch>`
