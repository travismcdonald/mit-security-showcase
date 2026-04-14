# MIT Security Showcase

A curated top-20 of MIT-licensed cybersecurity, infosec, and AI-security projects on GitHub.

## Method

I searched GitHub for MIT-licensed repositories in security, infosec, cybersecurity, and AI-security, then ranked them by a blend of:
- popularity, mainly stars,
- practical usefulness,
- breadth of real-world security value,
- and whether they matter in modern AI-security workflows.

## Why the AI-security section matters most

AI has become a new attack surface, a new defender, and a new toolchain. The repos below that focus on AI security, red-teaming, MCP safety, and agent guardrails are the most strategically important part of this list.

For the full breakdown, see [resources/deep-dive.md](resources/deep-dive.md) and the structured dataset in [data/projects.json](data/projects.json).

## Top 20

1. **[trimstray/the-book-of-secret-knowledge](https://github.com/trimstray/the-book-of-secret-knowledge)**, 214k stars  
   Massive security/sysadmin knowledge base. It is one of the best “keep this open forever” references for practitioners who need commands, workflows, and shortcuts fast.

2. **[sherlock-project/sherlock](https://github.com/sherlock-project/sherlock)**, 80k stars  
   Username OSINT across hundreds of sites. Valuable for investigations, threat intel, fraud work, and recon.

3. **[swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)**, 76k stars  
   One of the most useful payload and bypass collections for web app security testing.

4. **[danielmiessler/SecLists](https://github.com/danielmiessler/SecLists)**, 70k stars  
   The canonical wordlist and enumeration companion for security testing.

5. **[mitmproxy/mitmproxy](https://github.com/mitmproxy/mitmproxy)**, 43k stars  
   Best-in-class intercepting proxy for understanding HTTP traffic, APIs, and TLS behavior.

6. **[Lissy93/web-check](https://github.com/Lissy93/web-check)**, 32k stars  
   Clean OSINT and site-recon tool that makes web exposure analysis easy and fast.

7. **[StevenBlack/hosts](https://github.com/StevenBlack/hosts)**, 30k stars  
   Simple, effective privacy and malware-blocking via curated hosts lists.

8. **[projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei)**, 27k stars  
   A fast vulnerability scanner with a strong community ecosystem. Extremely useful for modern attack-surface validation.

9. **[OpenZeppelin/openzeppelin-contracts](https://github.com/OpenZeppelin/openzeppelin-contracts)**, 27k stars  
   Secure smart-contract foundations. Essential for anyone shipping serious Solidity code.

10. **[gitleaks/gitleaks](https://github.com/gitleaks/gitleaks)**, 25k stars  
   One of the most practical secret-scanning tools for CI/CD and developer workflows.

11. **[The-Art-of-Hacking/h4cker](https://github.com/The-Art-of-Hacking/h4cker)**, 25k stars  
   Huge curated repository covering ethical hacking, DFIR, exploit dev, reverse engineering, and AI security. One of the most broadly valuable references here.

12. **[shieldfy/API-Security-Checklist](https://github.com/shieldfy/API-Security-Checklist)**, 23k stars  
   Excellent API hardening checklist. Useful for development, review, and release gates.

13. **[drduh/macOS-Security-and-Privacy-Guide](https://github.com/drduh/macOS-Security-and-Privacy-Guide)**, 22k stars  
   Practical hardening guide for Apple desktops and laptops.

14. **[twpayne/chezmoi](https://github.com/twpayne/chezmoi)**, 19k stars  
   Secure dotfile management. Not flashy, but excellent for repeatable hardened workstations.

15. **[smicallef/spiderfoot](https://github.com/smicallef/spiderfoot)**, 17k stars  
   Strong OSINT and attack-surface mapping platform for threat intel and investigations.

16. **[slackhq/nebula](https://github.com/slackhq/nebula)**, 17k stars  
   Secure overlay networking with real value for internal tooling and protected access paths.

17. **[sundowndev/hacker-roadmap](https://github.com/sundowndev/hacker-roadmap)**, 15k stars  
   Good high-level roadmap for pentesting and security skill-building.

18. **[ffuf/ffuf](https://github.com/ffuf/ffuf)**, 15k stars  
   Fast web fuzzer that remains a staple for discovery and content enumeration.

19. **[farhanashrafdev/90DaysOfCyberSecurity](https://github.com/farhanashrafdev/90DaysOfCyberSecurity)**, 14k stars  
   Structured learning path for people building security fundamentals.

20. **[projectdiscovery/httpx](https://github.com/projectdiscovery/httpx)**, 9k stars  
   Fast HTTP probing toolkit, very useful in recon pipelines and large-scale discovery.

## AI Security Spotlight

These are the most strategically important projects in the list.

### 1. [microsoft/PyRIT](https://github.com/microsoft/PyRIT)
AI red-teaming framework for generative AI systems. This is directly useful for finding jailbreak risk, prompt injection paths, and safety gaps in LLM applications.

### 2. [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)
MCP-based orchestration for security tooling. Powerful because it bridges AI agents with real offensive-security workflows.

### 3. [anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review)
AI-assisted security review pipeline. Valuable for catching vulnerability patterns during code changes.

### 4. [cyproxio/mcp-for-security](https://github.com/cyproxio/mcp-for-security)
Turns security tools into AI-accessible MCP servers. This is exactly where AI workflow integration becomes operationally useful.

### 5. [FuzzingLabs/mcp-security-hub](https://github.com/FuzzingLabs/mcp-security-hub)
A growing bridge between AI assistants and offensive security tooling. Useful for automation, research, and agent-driven testing.

### 6. [slowmist/MCP-Security-Checklist](https://github.com/slowmist/MCP-Security-Checklist)
Important for securing agent/tool ecosystems before they become a liability.

### 7. [GoPlusSecurity/agentguard](https://github.com/GoPlusSecurity/agentguard)
Security guardrails for AI agents. This is the kind of project that matters once agents can act on real systems.

### 8. [Azure/Security-Copilot](https://github.com/Azure/Security-Copilot)
Vendor-facing sample code for AI-powered security workflows. Useful as a signal for how large security teams will operationalize generative AI.

### 9. [GH05TCREW/pentestagent](https://github.com/GH05TCREW/pentestagent)
Agent framework for black-box security testing, useful when you want LLMs to assist with real pentest workflows.

### 10. [samugit83/redamon](https://github.com/samugit83/redamon)
Agentic red-team framework that pushes AI into end-to-end security operations.

## Bottom line

If I had to pick the most impactful projects for modern security work, the short list would be:
- **PyRIT** for AI red-teaming,
- **hexstrike-ai** and **mcp-for-security** for agentic security automation,
- **gitleaks** for secrets,
- **nuclei** for vulnerability validation,
- **PayloadsAllTheThings** and **SecLists** for depth and coverage.

## Sources

All repositories were searched on GitHub and filtered for MIT licensing.
