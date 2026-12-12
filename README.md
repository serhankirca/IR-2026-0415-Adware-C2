# Incident Response & Threat Hunting Reports

Professional case studies and incident response reports prepared by Serhan Kırca.

## IR-2026-0415 — Adware/C2 Infrastructure Destruction

**Date:** 15 April 2026  
**TLP:** CLEAR  
**Focus:** Local persistence via LOLBins (Opera.exe), Registry Run keys, C2 communication over Cloudflare

### Key Findings
- Persistence through HKCU Run keys using `explorer.exe`
- Abuse of legitimate Opera.exe process (LOLBins)
- C2 domains: demotrix.org, rel-s.com

### Techniques Covered
- Registry analysis
- Process and command-line analysis
- Network forensics (Wireshark)
- MITRE ATT&CK mapping
- Containment & eradication steps

Download Full Report (PDF)](./IR-2026-0415_Adware_C2.pdf
