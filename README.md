# CS 405: Secure Coding

Acram Kiyingi · Southern New Hampshire University · Fall 2026

This repository is my CS 405 portfolio. Its centerpiece is the **Green Pace security policy**: ten C++ coding standards tied to SEI CERT rules and ten core security principles, plus encryption and Triple-A (authentication, authorization, accounting) policies. The presentation shows how that policy is enforced with automation and unit tests. The coding activities underneath it are where each standard came from.

| Artifact | Files |
|---|---|
| **Project One: Security Policy** | `CS 405 Project One - Green Pace Security Policy - Kiyingi.docx` |
| **Project Two: Security Policy Presentation** | `CS 405 Project Two - Green Pace Security Policy Presentation - Kiyingi.pptx` · `CS 405 Project Two - Script - Kiyingi.docx` (transcript and video link) · `CS 405 Project Two - Test and Scan Source - Kiyingi.zip` |
| **Portfolio reflection** | `CS 405 8-2 Journal - Portfolio Reflection - Kiyingi.docx` |
| **Coding activities** | the six activity ZIPs listed below |

## Project One: Green Pace security policy

| Standard | CERT rule | Topic | Level (1–5) |
|---|---|---|---|
| STD-001-CPP | INT31-C | Integer conversions | 4 |
| STD-002-CPP | INT32-C | Signed integer overflow | 5 |
| STD-003-CPP | STR50-CPP | String storage and null terminators | 5 |
| STD-004-CPP | STR02-C, CWE-89 | SQL injection (parameterized queries) | 5 |
| STD-005-CPP | MEM50-CPP | Use after free | 5 |
| STD-006-CPP | PRE31-C | Side effects in assertions | 1 |
| STD-007-CPP | ERR51-CPP | Handle all exceptions; no error hiding | 2 |
| STD-008-CPP | EXP34-C | Null pointer dereference | 5 |
| STD-009-CPP | MEM51-CPP | Matching allocation and deallocation | 5 |
| STD-010-CPP | EXP53-CPP | Uninitialized memory | 4 |

Each standard has a noncompliant and a compliant example, mapped principles, a CERT risk assessment, and automated detection tools. The policy also defines where each check runs in the DevSecOps pipeline, encryption at rest, in flight, and in use, and Triple-A policies built on Active Directory.

## Project Two: presentation, unit tests, and scan

- **Unit tests:** a Google Test suite for STD-002 (signed overflow in `addToBalance`), with six tests and twelve test cases. All pass against the compliant code. Rebuilt against the noncompliant code, nine of the twelve fail and UndefinedBehaviorSanitizer reports the overflow.
- **Automated scan:** all ten noncompliant policy examples were run through compiler warnings, clang-tidy, Cppcheck, a custom Semgrep rule, sanitizers, and Valgrind. Every example was caught by at least one tool. Static analysis alone caught eight of ten; STD-002 and STD-008 surfaced only at runtime.
- Build commands and logs are in `ProjectTwo/README.md` inside the ZIP.

## Coding activities

| Module | Activity | File |
|---|---|---|
| 1-3 | Numeric overflow | `Kiyingi_CS405_Module1_Numeric_Overflow_Source.zip` |
| 2-2 | SQL injection | `2-2 SQLInjection Source - Acram Kiyingi.zip` |
| 4-1 | Exceptions | `CS405_4-1_Exceptions_Source_Acram_Kiyingi.zip` |
| 4-2 | Unit testing | `CS405_4-2_Unit_Testing_Source_Acram_Kiyingi.zip` |
| 5-2 | Encryption | `CS405_5-2_Encryption_Kiyingi.zip` |
| 5-3 | Static code analysis | `CS405_5-3_Static_Analysis_Kiyingi.zip` |

## What this course changed

Security is not a step at the end. A shared coding standard makes review objective, risk ratings decide what gets fixed first, and no single tool is enough: the overflow every static tool missed was caught only by a sanitizer-instrumented test. Zero trust carries the same rule from input validation to identity: verify every request, every time.

AI acknowledgment: I used Claude (Anthropic) to help prepare these artifacts, as noted in each document.
