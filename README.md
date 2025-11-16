# Cyber Security Internship – Task 2: Phishing Email Analysis

## Objective
Identify phishing characteristics in a suspicious email sample  
Tools: Email text file, free online header analyzer  
Deliverables: Report listing phishing indicators found


## What I Did (Step-by-Step)


 1  Obtained a realistic phishing email sample (Aadhaar update scam) -Google Search 
 2  Saved email as `phishing_email.txt`
 3  Created fake headers to simulate real email ( Manual )
 4  Analyzed headers using MX Toolbox-[mxtoolbox.com/EmailHeaders.aspx](https://mxtoolbox.com/EmailHeaders.aspx) 
 5  Identified suspicious link & urgent language -Browser hover 
 6  Checked spelling/grammar (Manual review )
 7  Wrote detailed report in `REPORT.md` (Markdown )

## Key Findings (Phishing Indicators)


 1 Sender Spoofing- Yes  -'From: uidai-support@gov-in.co' ≠'uidai.gov.in' 
 2 Header Discrepancy -Yes -SPF FAILED for IP '45.79.135.22'
 3 Suspicious Link- Yes - 'https://aadhar-update-gov.in/verify' → Fake domain 
 4 Urgent Language-Yes-"Action Needed by 16-Nov-2025", "deactivation"
 5 Mismatched URL-Yes -Hover shows fake domain 
 6 Spelling/Grammar Errors-No-None found (advanced phishing) 

## Technical Proof: Header Analysis (MX Toolbox)

Tool Used: [https://mxtoolbox.com/EmailHeaders.aspx](https://mxtoolbox.com/EmailHeaders.aspx)  
Input: 'email_headers.txt'  
Critical Red Flags:

- SPF Alignment: FAILED → Domain 'gov.in.co' not in SPF record
- SPF Authentication: FAILED → IP '45.79.135.22' not authorized
- Reply-To: 'help@aadhaar-fake.i' → Hacker domain
- No DKIM Signature → Email not signed

Screenshots:
- 'header_analysis_1.png'-SPF failures
- 'header_analysis_2.png' - Full header table
- 'header_analysis_3.png' - SPF record details
- 'header_analysis_4.png'- Dmarc record details




