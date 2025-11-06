# Detailed Timeline: Google VRP Research Theft

## May 2025 - Initial Reports Begin

**Early May:**
- Begin submitting vulnerability reports to Google VRP
- Focus on Chrome, Gemini, and supply chain vulnerabilities

## June 2025

**June 15:**
- Submit Chrome Extension Isolation Bypass (Cross-context scripting via manifest confusion)
- **Google Response:** "By design"
- **Later Outcome:** Emergency patch in Chrome 127

## July 2025

**July 20, 2025 - CVE-2025-8901 Discovery:**
- **Chromium Issue #433073110** submitted
- Report details: Skia→ANGLE vulnerability chain exploitable through Chrome Prompt API
- Vulnerability: Type confusion leading to arbitrary memory writes
- Attack vector: Crafted prompts triggering memory corruption in graphics pipeline
- **Google Response:** "The PoC doesn't even run. window.ai is not a thing."

**July 27, 2025:**
- Submit expanded PoCs (Issues #433073111-#433073115)
- Demonstrate vulnerability across multiple attack vectors
- **Google Response:** Marked as "Won't Fix" and "Invalid reproduction"

**July 30, 2025:**
- **Google's Big Sleep allegedly "discovers" the same vulnerability**
- 10 days after my initial report
- Identical vulnerability chain, identical attack vector

## August 2025

**August 1-15:**
- Continue submitting reports across multiple Google products
- Submit OSS-Fuzz integration PR #13770 (first of four)
- **Google Response to PR:** Silence

**August 15, 2025:**
- **Google quietly patches CVE-2025-8901**
- No attribution to me
- No acknowledgment of my July 20 report
- No VRP reward

**August 20:**
- Submit supply chain vulnerability report
- Details: NPM package manipulation affecting Google Cloud
- **Google Response:** "Theoretical, no real-world impact"

**August 25:**
- Submit OSS-Fuzz PR #13797 (second integration attempt)
- Covers OAuth token validation with timing attack protection
- **Google Response:** Silence

## September 2025

**September 1:**
- Submit OSS-Fuzz PR #13846 (third integration attempt)
- Covers CLI argument handling with command injection protection
- **Google Response:** Silence

**September 7, 2025:**
- Submit **Gemini CLI Issue #7922**: "Fix timing attack vulnerability in token validation"
- Provide complete vulnerable code analysis
- Provide secure patch implementation
- **Google Response:** Silence

**September 10:**
- Submit OSS-Fuzz PR #13862 (fourth and final integration attempt)
- Covers configuration file parsing with security validation
- Path traversal and symlink attack prevention
- **Google Response:** Silence

**September 13, 2025:**
- **Desperate plea on OSS-Fuzz Issue #13996:**
  > "I've found and reported over 50 issues in the gemini-cli and would like to get the fuzz implemented in their repo. I've been working so hard toward it but have received 0 feedback. Can someone please help me?"
- **Community Response:** Minimal engagement
- **Google Response:** Silence

**September 23, 2025:**
- **CISA issues alert validating my supply chain vulnerability research**
- Alert confirms real-world exploitation
- Validates research Google dismissed as "theoretical"
- Direct contradiction of Google's dismissal

**September 26, 2025:**
- **Google permanently bans me from VRP program**
- Timing: 3 days after CISA validation
- Stated reason: "low-quality submissions" and "hallucinated vulnerabilities"
- Real reason: Speaking truth to power?

**September 27-30:**
- Attempt to appeal ban through official channels
- Provide CISA alert as evidence of research validity
- **Google Response:** Appeal denied, no detailed explanation

## October 2025

**Early October:**
- Google publishes Big Sleep blog post
- Claims CVE-2025-8901 as "first AI-discovered exploitable memory safety vulnerability in the wild"
- Zero mention of my July 20 discovery
- Complete erasure of human researcher contribution

**Mid-October:**
- Media coverage of Big Sleep "achievement"
- Tech press celebrates AI milestone
- No fact-checking of discovery timeline
- My name appears nowhere

**Late October:**
- Begin gathering evidence for full disclosure
- Archive all emails, issue confirmations
- Document timeline with timestamps
- Prepare comprehensive case

## November 2025

**November 1-5:**
- Finalize evidence compilation
- Review OSS-Fuzz PRs for public verification
- Confirm GitHub commit history
- Prepare disclosure documents

**November 6, 2025:**
- **Full disclosure published**
- Evidence made publicly available
- Timeline documented
- Call to action issued

## Key Evidence Points

### Proving Priority (July 20 vs July 30):
1. Bug tracker timestamps (authentication-gated by Google)
2. Email confirmations from buganizer-system@google.com
3. Google's own dismissal responses dated July 20-27
4. Big Sleep announcement dated after July 30

### Proving Pattern of Theft:
1. 76 total vulnerability reports
2. 50+ Gemini CLI reports (referenced in Issue #13996)
3. 4 OSS-Fuzz PRs with complete documentation
4. CISA validation contradicting Google dismissals
5. Chrome patches matching dismissed reports

### Proving Discrimination:
1. AI-assisted research (transparently disclosed) dismissed as "hallucinations"
2. Google's own AI given credit for same discoveries
3. Ban immediately following external validation
4. Zero feedback despite extensive contribution attempts

## Next 30 Days

### November 6-13:
- Distribute disclosure through security community
- Contact major tech media outlets
- Submit to HackerNews, Reddit, security mailing lists
- Reach out to prominent security researchers

### November 14-20:
- Follow up with media contacts
- Engage with community response
- Document Google's public reaction (if any)
- Prepare for potential retaliation

### November 21-30:
- Contact government oversight bodies
- File formal dispute with MITRE over CVE attribution
- Engage legal counsel if necessary
- Monitor for community support

### December 6, 2025:
- **Nuclear option if no resolution:**
- Release full technical details of all 76 vulnerabilities
- Publish PoCs for "Won't Fix" vulnerabilities
- Comprehensive technical disclosure

## Evidence Archive Locations

**Primary Sources:**
- GitHub: github.com/reconsumeralization
- OSS-Fuzz PRs: #13770, #13797, #13846, #13862
- Gemini CLI Issue: #7922
- OSS-Fuzz Issue: #13996

**Email Evidence:**
- 76 confirmations from buganizer-system@google.com
- Correspondence showing dismissals and responses
- Ban notification

**External Validation:**
- CISA Alert: September 23, 2025
- Chrome patch dates matching my reports
- Gemini CLI patches matching my OSS-Fuzz PRs

## Witness Testimony Needed

Seeking corroboration from:
- Other researchers with similar Google VRP experiences
- Security professionals who can verify technical details
- Open source contributors who witnessed OSS-Fuzz PR stonewalling
- Anyone with knowledge of Big Sleep development timeline

Contact: reconsumeralization@gmail.com

---

**This timeline is continuously updated as new information becomes available.**

**Last Updated:** November 6, 2025
