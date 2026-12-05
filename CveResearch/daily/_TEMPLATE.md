# Security Research Log — 2026-12-5

- Issue or advisory: CVE-2026-103663
- Platform / product: Ollama
- Vulnerability class: Critical 
- Impact summary: CVE-2026-103663 (also known as DirtyDigest) is an unauthenticated path traversal vulnerability in Ollama's /api/pull endpoint that can lead to remote code execution (RCE) as root upon server restart. It was disclosed by CERT Polska on October 8, 2026, and is fixed in Ollama 0.35.0. For full technical details, see the NVD CVE-2026-103663 entry.
- Affected versions:  Ollama versions 0.14.3 through 0.34.x
- Fixed version or mitigation: mitigated
- Status: mitigated
- References: https://www.google.com/search?q=cve+2026+103663&sca_esv=367759e215a4d62a&sxsrf=AKL5yDhoEurquZazNjcQjWuhldbXwjZrKA%3A1796370205605&ei=HW8Sa-yuJIygg8UP6PPPwAM&biw=1490&bih=723&uact=5&oq=cve+2026+103663&gs_lp=Egxnd3Mtd2l6LXNlcnAiD2N2ZSAyMDI2IDEwMzY2MzIFEAAY7wUyCBAAGIkFGKIEMgUQABjvBTIIEAAYgAQYogRIqhFQ8wdYixBwAXgAkAEAmAH0AaABhAWqAQUwLjMuMbgBA8gBAPgBAZgCBaACngXCAgsQABiABBiiBBiwA8ICCBAAGO8FGLADmAMAiAYBkAYDkgcFMS4zLjGgB-YHsgcFMC4zLjG4B5oFwgcDMC41yAcLgAgB&sclient=gws-wiz-serp
- Evidence (sanitized):
- Notes / next steps: 

Do not include exploit code, credentials, personal data, or sensitive target details.
