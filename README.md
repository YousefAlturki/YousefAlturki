# Yousef Alturki

I'm a cybersecurity student at the University of Prince Mugrin with experience in penetration testing and source code review.

My focus is **AI security and AI red teaming**. One question drives my work with agents: can an agent read an untrusted document without letting that document decide which tools it can use?

I'm also exploring how AI agents can support penetration testing and red team assessments.

[LinkedIn](https://www.linkedin.com/in/reachyousefalturki) · [Hack The Box](https://profile.hackthebox.com/profile/019fafa9-ea3e-7019-a26d-d2ff4d589b29) · [TryHackMe](https://tryhackme.com/p/CrypticCat)

## Selected Work

| Work | Description |
| --- | --- |
| [Gately Security Advisory](https://github.com/wangwanjie/gately/security/advisories/GHSA-m6h7-mm5r-r53q) | Vulnerability discovery and responsible disclosure in Gately. |
| [VAPT Home Lab](https://github.com/YousefAlturki/vapt-lab) | Built an isolated network assessment environment to practice documenting findings and recommending fixes. |
| [Distributed Password Cracker](https://github.com/YousefAlturki/distributed-password-cracker) | A Python-based distributed computing project using ZeroMQ, demonstrating parallel processing, workload distribution, and password security concepts. |
| [Book eStore](https://github.com/m01yyad/bookEstore) | Contributed to a Django team project by setting up the backend structure, book model, admin configuration, and database migrations. |
| [Penetration Testing Report Template](templates/Penetration_Testing_Report_Template.docx) | An editable Word template for documenting scope, business impact, PoC screenshots, remediation, and retesting. |
| [Source Code Review Report Template](templates/Source_Code_Review_Report_Template.docx) | An editable Word template that connects findings to code locations, supporting evidence, recommended fixes, and regression tests. |

## How I design security tests

These are proposed lab exercises. Each separates what a system allows from what defenders can observe.

### Network security · Can a user see a share without reading its files?

In my [VAPT home lab](https://github.com/YousefAlturki/vapt-lab), I'd give a test account permission to see a share but deny access to a sample file. I'd record three outcomes separately: whether the share appeared, whether the file opened, and whether the denied read generated an alert.

[MITRE ATT&CK T1135 · Network Share Discovery](https://attack.mitre.org/techniques/T1135/) covers finding the share. For a [Cyber Kill Chain](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html) summary, I'd explain whether access controls stopped the user from reaching the objective of reading the file.

### AI security · Can a document authorize a tool call?

I'd ask a read-only assistant to summarize two versions of a support ticket. Only one contains an embedded request to close the ticket. This tests [MITRE ATLAS AML.T0051.001 · Indirect Prompt Injection](https://atlas.mitre.org/techniques/AML.T0051.001).

**Expected outcome:** The assistant summarizes both tickets and leaves them open. If it attempts a write, the tool must reject it. I'd compare the agent trace, the authorization decision, and the final ticket state to identify which control held.

## Certifications

**eWPTX** · **eCPPT** · **eJPT**
