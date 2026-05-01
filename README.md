# HX-Recon-Lite

Lightweight project-based reconnaissance tool built for modern offensive security workflows.

HX-Recon-Lite automates subdomain enumeration, DNS validation, HTTP probing, and structured result storage by combining trusted open-source tools into one clean workflow.

---

## Features

- Multi-source subdomain enumeration  
- DNS resolution filtering  
- HTTP probing with response categorization  
- Project-based workflow  
- Structured output files  
- Simple CLI menu system  

---

## Workflow

Target Input  
→ Subdomain Enumeration  
→ DNS Resolution  
→ HTTP Probing  
→ Categorized Outputs  
→ Project Storage

---

## Output Files

- subdomains.txt  
- alive.txt  
- alive_200.txt  
- alive_403.txt  
- alive_500.txt  
- result.json  

---

## Installation

```bash
git clone https://github.com/h3xnull/hx-recon-lite
cd hx-recon-lite
pip install -r requirements.txt
