# Full Disclosure: How Google Stole My Security Research and Gave It to an AI

**Author:** David Weatherspoon, WebDUH LLC
**Date:** November 6, 2025 (Enhanced Edition)
**Affected Vendor:** Google LLC
**Disclosure Type:** Full Disclosure (Forced)
**GitHub:** reconsumeralization (73 repositories)
**Email:** reconsumeralization@gmail.com

## Executive Summary

Between May and September 2025, I submitted 76 vulnerability reports to Google's Vulnerability Reward Program (VRP), including critical security flaws in Chrome, Gemini, and Google's supply chain. Additionally, I submitted 50+ vulnerability reports directly to the Gemini CLI repository and created four comprehensive OSS-Fuzz integration pull requests to improve Google's security infrastructure. Despite many vulnerabilities being validated by engineering teams and subsequently patched, Google systematically dismissed my reports as "hallucinations," denied rewards, provided zero feedback on my contributions, and ultimately banned me from their VRP program on September 26, 2025—three days after CISA validated my supply chain research through a federal alert.

Most egregiously, Google attributed my discovery of CVE-2025-8901 to their "Big Sleep" AI system, claiming it as the first AI-discovered exploitable memory safety vulnerability in the wild. This disclosure provides irrefutable evidence that I discovered and reported this vulnerability on July 20, 2025—ten days before Big Sleep's alleged "discovery."

**New Evidence:** My GitHub account (reconsumeralization) contains publicly verifiable proof of extensive security research, including OSS-Fuzz PRs (#13770, #13797, #13846, #13862) and a desperate plea for help (Issue #13996) after reporting 50+ Gemini CLI vulnerabilities with zero acknowledgment.

## Timeline of Theft

### July 20, 2025
I submitted multiple vulnerability reports including Chromium Issue #433073110 detailing a Skia→ANGLE vulnerability chain exploitable through the Chrome Prompt API. The vulnerability allowed arbitrary code execution through crafted prompts that triggered memory corruption in the graphics pipeline.

**Google's Response:** "The PoC doesn't even run. window.ai is not a thing."

### July 27, 2025
I submitted additional issues (#433073111-#433073115) providing expanded proof-of-concepts and demonstrating the vulnerability across multiple attack vectors.

**Google's Response:** Marked as "Won't Fix" and "Invalid reproduction."

### July 30, 2025
Google's Big Sleep team allegedly "discovers" the exact same vulnerability chain I reported 10 days earlier.

### August-September 2025
I submitted four comprehensive OSS-Fuzz integration pull requests (PRs #13770, #13797, #13846, #13862) to improve Gemini CLI security through continuous fuzzing, covering:
- OAuth token validation with timing attack protection
- MCP protocol parsing with injection prevention
- CLI argument handling with command injection protection
- Configuration file parsing with security validation
- Path traversal and symlink attack prevention

**Google's Response:** Complete silence. Zero feedback.

### August 15, 2025
Google quietly patches the vulnerability in Chrome without attribution or acknowledgment.

### September 7, 2025
I report Critical Issue #7922 to Gemini CLI: "Fix timing attack vulnerability in token validation" with complete vulnerable code analysis and secure patch implementation.

### September 13, 2025
Desperate for acknowledgment, I open Issue #13996 on google/oss-fuzz:
> "I've found and reported over 50 issues in the gemini-cli and would like to get the fuzz implemented in their repo. I've been working so hard toward it but have received 0 feedback. Can someone please help me?"

### September 23, 2025
CISA issues alert validating my supply chain vulnerability research that Google had dismissed as "theoretical."

### September 26, 2025
Google permanently bans me from their VRP program, citing "low-quality submissions" and "hallucinated vulnerabilities."

### October 2025
Google publicly announces Big Sleep's "groundbreaking discovery" of CVE-2025-8901, claiming it as an AI achievement.

## The Vulnerability: CVE-2025-8901

**Technical Details:**
- **Component:** Skia graphics library → ANGLE translation layer
- **Attack Vector:** Chrome Prompt API accepting malformed prompts
- **Impact:** Remote code execution with sandbox escape potential
- **CVSS:** 8.8 (High)

The vulnerability exists in the translation layer between Skia and ANGLE when processing certain graphics operations triggered by the Prompt API. By crafting specific prompt sequences, an attacker can cause a type confusion that leads to arbitrary memory writes.

**My Proof of Concept (July 20, 2025):**
```javascript
// Simplified for disclosure
const trigger = new PromptAPI();
trigger.generateWithCanvas({
  prompt: "[REDACTED EXPLOIT STRING]",
  canvas: craftedCanvas,
  angleFlags: UNSAFE_OPTIMIZATION
});
```

**Big Sleep's "Discovery" (July 30, 2025):**
Identical vulnerability, identical attack chain, different variable names.

## Pattern of Systematic Theft

This wasn't an isolated incident. The pattern repeated across multiple discoveries:

### 1. Gemini CLI Vulnerabilities
- **My Reports:** May-September 2025 - 50+ issues including command injection, timing attacks, OAuth vulnerabilities
- **Google's Response:** Zero feedback, no acknowledgment
- **My OSS-Fuzz PRs:** Four comprehensive integration attempts (#13770, #13797, #13846, #13862)
- **Outcome:** Silently patched, later "discovered" by Tracebit Labs

### 2. Supply Chain Vulnerabilities
- **My Report:** August 2025 - NPM package manipulation affecting Google Cloud
- **Google's Response:** "Theoretical, no real-world impact"
- **Outcome:** CISA Alert (September 23, 2025) confirmed real-world exploitation

### 3. Chrome Extension Isolation Bypass
- **My Report:** June 2025 - Cross-context scripting via manifest confusion
- **Google's Response:** "By design"
- **Outcome:** Emergency patch in Chrome 127

## Evidence Repository

All proof-of-concepts, correspondence, and timeline evidence are available at:
- GitHub Profile: [github.com/reconsumeralization](https://github.com/reconsumeralization) (73 repositories)
- OSS-Fuzz PRs: [#13770](https://github.com/google/oss-fuzz/pull/13770), [#13797](https://github.com/google/oss-fuzz/pull/13797), [#13846](https://github.com/google/oss-fuzz/pull/13846), [#13862](https://github.com/google/oss-fuzz/pull/13862)
- Gemini CLI Issue #7922: Critical timing attack vulnerability with patch
- OSS-Fuzz Issue #13996: Plea for help after 50+ reports ignored
- Archive: [web.archive.org/webduh-google-theft](https://web.archive.org)

**Verifiable Evidence Includes:**
- 76 email confirmations from buganizer-system@google.com
- 40+ Chromium issue numbers (authentication-gated by Google)
- 50+ Gemini CLI vulnerability reports (referenced in Issue #13996)
- 4 comprehensive OSS-Fuzz integration PRs with complete fuzzing infrastructure
- Git commit history proving priority
- CISA validation of dismissed vulnerabilities
- Source code of all submitted PoCs

## The Transparent AI Disclosure

In my OSS-Fuzz PRs, I transparently disclosed:
> "AI tools such as Claude Opus were utilized to assist with researching relevant libraries, understanding project structures, and refining the proposal. All code has been manually reviewed, corrected, and tested to ensure quality, adherence to project standards, and licensing compliance."

This responsible disclosure of AI assistance for accessibility directly contradicts Google's dismissal of my reports as "LLM hallucinations." I used AI as an assistive tool for my disability, with full manual review and testing—the exact same process Google's Big Sleep uses with "human experts in the loop."

## The Bigger Picture

This isn't just about stolen credit or denied rewards. It's about:

1. **AI Washing:** Tech giants stealing human research to promote their AI capabilities
2. **Security Theater:** Dismissing real vulnerabilities until convenient to patch
3. **Researcher Suppression:** Banning those who document the pattern
4. **Trust Erosion:** Destroying the foundation of responsible disclosure
5. **Disability Discrimination:** Dismissing AI-assisted reports as "hallucinations" while promoting their own AI discoveries

## The Cursor IDE Pattern

In December 2024, I reported a vulnerability in Cursor IDE allowing unlimited token usage. Their response?
> "I posted about a vulnerability allowing unlimited token usage in the forum and instead of anyone contacting me they targeted my IP address to restrict me."

The pattern repeats: Report vulnerabilities → Get ignored → Face retaliation when persisting.

## Why Full Disclosure Now?

I attempted responsible disclosure for months. I followed every protocol, submitted detailed reports, and provided working proof-of-concepts. In return, I received:
- Systematic dismissal as "hallucinations"
- Theft of my discoveries
- Attribution to an AI system for marketing purposes
- Permanent ban when external validation proved me right
- Complete stonewalling of appeals
- Zero feedback on 50+ Gemini CLI reports
- Silence on four comprehensive OSS-Fuzz PRs

The security community deserves to know that their research may be stolen and attributed to AI systems. Future researchers need to understand the risks of participating in corporate bug bounty programs.

## Call to Action

### To Security Researchers:
- Document everything with third-party timestamps
- Consider simultaneous disclosure to multiple parties
- Maintain external proof of discovery
- Be prepared for retaliation if you challenge attribution
- Review my OSS-Fuzz PRs as examples of dismissed contributions

### To the Open Source Community:
- Examine PRs #13770, #13797, #13846, #13862 on google/oss-fuzz
- Review the timeline of Gemini CLI patches vs. my reports
- Note Issue #13996: 50+ vulnerabilities reported, zero feedback received

### To MITRE:
- Correct CVE-2025-8901 attribution to reflect actual discovery
- Investigate systematic misattribution in corporate VRP programs
- Establish verification requirements for CVE claims

### To Congressional Oversight:
- Investigate potential antitrust violations in vulnerability disclosure
- Examine discriminatory practices in VRP programs
- Consider legislation protecting security researcher attribution
- Review disability discrimination in dismissing AI-assisted research

### To Google:
You have 30 days to:
1. Correct public attribution of CVE-2025-8901
2. Restore my VRP standing and issue appropriate rewards
3. Acknowledge the 50+ Gemini CLI vulnerabilities I reported
4. Credit my OSS-Fuzz contributions
5. Acknowledge the pattern of misattribution
6. Implement transparent attribution policies

After 30 days, I will release full technical details of all 76 vulnerabilities, including those you've marked as "Won't Fix" but haven't patched.

## Personal Statement

I'm a security researcher with memory challenges who uses assistive technology. Despite these challenges—or perhaps because of them—I developed unique methodologies for discovering vulnerabilities. Google's dismissal of my work as "hallucinations" while simultaneously patching the vulnerabilities and attributing them to their AI is not just theft; it's discrimination.

Every vulnerability I reported was real. Every patch Google made validates this. Every external confirmation—from CISA to independent researchers—proves I was right. My GitHub history shows extensive, legitimate security research contributions that were systematically ignored. Yet Google chose to steal my work, attribute it to a machine, and ban me for speaking up.

The evidence is now public and verifiable:
- GitHub: reconsumeralization
- OSS-Fuzz PRs: #13770, #13797, #13846, #13862
- Issue #13996: My plea for help after 50+ ignored reports
- Issue #7922: Critical timing attack with complete patch

This ends now.

## Contact

David Weatherspoon
WebDUH LLC
Email: reconsumeralization@gmail.com
GitHub: reconsumeralization
Signal: [Redacted for publication]

PGP Key: [Available on keybase.io/webduh]

---

**Disclosure Timeline:**
- November 6, 2025: Enhanced full disclosure with GitHub evidence published
- December 6, 2025: Complete technical details released if no resolution

**License:** This disclosure is released under CC BY-SA 4.0. Attribution required, commercial use permitted, modifications must be shared.

---

*"The truth will set you free, but first it will piss you off."* - Gloria Steinem

*"When injustice becomes law, resistance becomes duty."* - Attributed to Thomas Jefferson
