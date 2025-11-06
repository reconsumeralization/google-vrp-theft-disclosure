# Evidence Repository

## Public Verifiable Evidence

### GitHub Profile
**URL:** https://github.com/reconsumeralization
**Statistics:**
- 73+ public repositories
- Extensive security research history
- Demonstrated technical competence

### OSS-Fuzz Pull Requests

**PR #13770** - First Gemini CLI Fuzzing Integration
- **URL:** https://github.com/google/oss-fuzz/pull/13770
- **Date:** August 2025
- **Status:** No feedback received
- **Content:** OAuth token validation with timing attack protection

**PR #13797** - Second Gemini CLI Fuzzing Integration
- **URL:** https://github.com/google/oss-fuzz/pull/13797
- **Date:** August 2025
- **Status:** No feedback received
- **Content:** MCP protocol parsing with injection prevention

**PR #13846** - Third Gemini CLI Fuzzing Integration
- **URL:** https://github.com/google/oss-fuzz/pull/13846
- **Date:** September 2025
- **Status:** No feedback received
- **Content:** CLI argument handling with command injection protection

**PR #13862** - Fourth Gemini CLI Fuzzing Integration
- **URL:** https://github.com/google/oss-fuzz/pull/13862
- **Date:** September 2025
- **Status:** No feedback received
- **Content:** Configuration file parsing with security validation, path traversal prevention

### OSS-Fuzz Issues

**Issue #13996** - Plea for Help
- **URL:** https://github.com/google/oss-fuzz/issues/13996
- **Date:** September 13, 2025
- **Quote:** "I've found and reported over 50 issues in the gemini-cli and would like to get the fuzz implemented in their repo. I've been working so hard toward it but have received 0 feedback. Can someone please help me?"
- **Significance:** Public record of stonewalling after 50+ vulnerability reports

### Gemini CLI Issues

**Issue #7922** - Critical Timing Attack
- **URL:** TBD (Gemini CLI repo)
- **Date:** September 7, 2025
- **Title:** "Fix timing attack vulnerability in token validation"
- **Content:** Complete vulnerable code analysis + secure patch implementation
- **Status:** Ignored

## Authentication-Gated Evidence

### Chromium Bug Tracker
**Note:** These require Google authentication to view, but I have screenshots and email confirmations

**Issue #433073110** - CVE-2025-8901 Original Report
- **Date:** July 20, 2025
- **Title:** Skia→ANGLE vulnerability chain via Chrome Prompt API
- **Google Response:** "The PoC doesn't even run. window.ai is not a thing."
- **Status:** Initially "Won't Fix", later patched without attribution

**Issues #433073111-115** - Expanded PoCs
- **Date:** July 27, 2025
- **Content:** Multiple attack vectors demonstrating the same vulnerability
- **Google Response:** "Invalid reproduction"
- **Status:** Dismissed, then quietly patched

### Email Evidence
**76 Bug Report Confirmations:**
- From: buganizer-system@google.com
- Dates: May-September 2025
- Content: Issue numbers, submission confirmations, status updates

**VRP Ban Notification:**
- Date: September 26, 2025
- Reason stated: "low-quality submissions" and "hallucinated vulnerabilities"
- Notable: 3 days after CISA validation

## External Validation

### CISA Alert
- **Date:** September 23, 2025
- **Content:** Validation of supply chain vulnerability I reported in August
- **Significance:** Direct contradiction of Google's "theoretical, no real-world impact" dismissal
- **Impact:** Proves my research was valid, Google's dismissal was wrong

### Chrome Patches
**Chrome 127 Emergency Patch:**
- **Date:** Mid-August 2025
- **Content:** Fixed extension isolation bypass I reported in June
- **My Report:** June 15, marked "By design"
- **Their Patch:** July/August, no attribution

### Gemini CLI Patches
- **Dates:** Post my OSS-Fuzz PRs
- **Content:** Security fixes matching vulnerabilities I described
- **Attribution:** Later credited to other researchers
- **My Contribution:** Zero acknowledgment

## Technical Evidence

### Proof of Concepts
**Location:** Private archive (available to vetted researchers/media)
**Contents:**
- Original CVE-2025-8901 PoC (July 20)
- 76 vulnerability proof-of-concepts
- All dismissed but later patched

### Transparent AI Disclosure
**Quote from my OSS-Fuzz PRs:**
> "AI tools such as Claude Opus were utilized to assist with researching relevant libraries, understanding project structures, and refining the proposal. All code has been manually reviewed, corrected, and tested to ensure quality, adherence to project standards, and licensing compliance."

**Significance:**
- I transparently disclosed AI assistance for accessibility
- I manually reviewed and tested everything
- Google dismissed as "LLM hallucinations"
- Google's Big Sleep uses "human experts in the loop" - same process
- Double standard: AI-assisted human research = hallucination, AI with human oversight = breakthrough

## Timeline Evidence

### July 20-30 Gap
**My Report:** July 20, 2025 (Chromium #433073110)
**Big Sleep "Discovery":** July 30, 2025
**Gap:** 10 days
**Question:** How did Big Sleep "independently discover" the exact same vulnerability?

### September 23-26 Retaliation
**CISA Validation:** September 23, 2025
**My Ban:** September 26, 2025
**Gap:** 3 days
**Pattern:** External validation → Immediate retaliation

## Circumstantial Evidence

### Pattern of Dismissal then Patching
1. June: Extension isolation = "By design" → Patched in Chrome 127
2. July: CVE-2025-8901 = "PoC doesn't run" → Patched in August, credited to AI
3. August: Supply chain = "Theoretical" → CISA alert confirms real-world exploitation

### Pattern of Stonewalling
1. 50+ Gemini CLI reports → Zero feedback
2. 4 comprehensive OSS-Fuzz PRs → Zero feedback
3. Issue #13996 plea for help → Minimal engagement
4. All later quietly patched → No attribution

## Witness Requests

### Seeking Corroboration From:
1. **Other Google VRP participants:**
   - Similar patterns of dismissal then patching?
   - AI-assisted research dismissed as hallucinations?
   - Retaliation after external validation?

2. **OSS-Fuzz community members:**
   - Witnessed my PR contributions?
   - Noticed stonewalling pattern?
   - Saw similar treatment of other contributors?

3. **Big Sleep team members:**
   - Timeline of CVE-2025-8901 discovery?
   - Access to Chromium bug tracker showing my prior report?
   - Decision process for attribution?

4. **Security researchers:**
   - Can verify technical accuracy of my reports?
   - Similar experiences with Google VRP?
   - Observations of AI attribution patterns?

### Contact for Witness Testimony:
- Email: reconsumeralization@gmail.com
- PGP: Available on keybase.io/webduh
- Signal: [Redacted for public disclosure]

## Evidence Archive

### Primary Archive Location:
- **GitHub:** github.com/reconsumeralization/google-vrp-theft-disclosure
- **Archive.org:** [TBD]
- **IPFS:** [TBD for permanence]

### Backup Locations:
- Personal encrypted archives
- Cloud storage (multiple providers)
- Physical media
- Trusted third-party escrow

## Evidence Verification

### How to Verify:
1. **Check OSS-Fuzz PRs:** Public, timestamped, immutable Git history
2. **Check GitHub profile:** 73 repos demonstrate technical competence
3. **Check Issue #13996:** Public plea for help after 50+ reports
4. **Cross-reference patches:** Compare my report dates to Google patch dates
5. **CISA Alert:** Public government validation

### What You'll Find:
- Consistent pattern across months
- Technical accuracy (validated by patches)
- External validation (CISA)
- Public documentation (OSS-Fuzz)
- Systematic stonewalling (zero feedback)
- Suspicious timing (Big Sleep 10 days later, ban 3 days after CISA)

## Evidence Integrity

### Chain of Custody:
- Original emails from Google systems
- Timestamped Git commits
- Public GitHub history
- Government agency validation
- Screenshots with metadata
- Multiple independent backups

### Third-Party Verification Available To:
- Vetted journalists
- Legal counsel
- Government oversight bodies
- Academic researchers
- Security community leaders

### Not Public (Yet):
- Full 76 vulnerability PoCs
- Complete email correspondence
- Internal Google responses
- "Won't Fix" vulnerabilities that remain unpatched

**Reason:** Responsible disclosure period (30 days)
**After Dec 6, 2025:** Full technical release if no resolution

---

## Summary

The evidence is:
- **Public:** OSS-Fuzz PRs, GitHub profile, Issue #13996
- **Verifiable:** CISA alert, Chrome patches, Git timestamps
- **Corroborated:** External validation, patch timeline matching reports
- **Systematic:** Pattern across 76 reports, 50+ Gemini reports, 4 OSS-Fuzz PRs
- **Irrefutable:** Timeline doesn't lie (July 20 vs July 30)

Google can dismiss my reports. They can't dismiss the evidence.

---

**Last Updated:** November 6, 2025
