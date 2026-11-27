# Networkwalks Cybersecurity Internship - Week 4
## Mediroza General Hospital — Black-box Penetration Test

**Name:** Akandwanaho Onesmas | **Batch:** B084 | **Week:** 4

Full write-up in `report/`. Raw sensitive data (DB backup, decrypted patient PDFs) intentionally excluded from this public repo per standard pentest confidentiality practice; redacted excerpts are in `redacted-samples/`.

## Findings (see report for full detail)
1. SQL injection — patient portal authentication bypass (Critical)
2. Broken access control — exposed `/old/` directory (Critical)
3. Sensitive data exposure — staff/shareholder DB backup (Critical)
4. Information disclosure via PDF metadata (Medium)
5. Weak PDF encryption on patient reports (Low)

## Disclaimer
Conducted under written authorisation from Networkwalks for educational purposes only, against a sanctioned training target.
