# AL-AMEEN-AKOREDE-SOCIAL-ENGINEERING-ATTACKS-RESEARCH-REPORT
# Social Engineering Attacks

> A research report on social engineering: phishing, pretexting, baiting, and quid pro quo.
> Statements labeled **Analysis** are the author's interpretation, not facts from the cited sources. Numbered links such as [[1]](#references) point to the [References](#references) section. Statistics describe the specific dataset named and should not be read as universal figures.

## Table of Contents

- [Introduction](#introduction)
- [1. Phishing](#1-phishing)
- [2. Pretexting](#2-pretexting)
- [3. Baiting](#3-baiting)
- [4. Quid Pro Quo](#4-quid-pro-quo)
- [Comparison Table](#comparison-table)
- [Organisational Recommendations](#organisational-recommendations)
- [Conclusion](#conclusion)
- [References](#references)

## Introduction

**Social engineering** is the manipulation of people into disclosing information, granting access, or taking unsafe actions. It targets human decision-making rather than software flaws. CISA describes attackers who use these techniques to gain access to systems, networks, or physical locations, or to obtain financial information, often by exploiting a person's willingness to help or trust in an apparently legitimate request [[1]](#references).

The approach stays effective because it uses ordinary psychological and organizational conditions. Attackers commonly lean on several levers:

- **Trust:** the message appears to come from a colleague, vendor, or known service.
- **Authority:** the request appears to come from a manager, an IT department, or an official body.
- **Urgency and fear:** a deadline or a threat of consequences discourages careful checking.
- **Curiosity and reward:** an attractive file, offer, or object invites interaction.
- **Helpfulness:** people naturally want to assist someone who appears to have a problem.

These levers are normal parts of working with others. A person who falls for a well-crafted request has not failed morally. The attacker has designed the scenario to look routine. This report therefore treats prevention as a shared responsibility between employees and the organization.

### Statistics in context

- **FBI IC3, 2024 (self-reported complaints to the FBI's Internet Crime Complaint Center):** the 2024 report covers 859,532 complaints and reported losses of more than $16 billion, a 33% increase over 2023. Phishing/spoofing was the most-reported crime type by number of complaints [[5]](#references). The report lists 193,407 phishing/spoofing complaints and $2,770,151,146 in business email compromise losses [[4]](#references). These figures count only incidents reported to the FBI and are not a measure of all crime.
- **Verizon 2025 Data Breach Investigations Report (DBIR), a dataset of incidents and breaches contributed by Verizon and its partners:** social actions in social engineering incidents are led by phishing and pretexting [[2]](#references). One analysis of the report states phishing accounted for 57% and pretexting for 30% of social engineering incidents in that dataset [[3]](#references).
- **Verizon 2026 DBIR (executive summary):** pretexting is described as an increasingly common initial access route for ransomware. The summary describes it as typically voice-based, but also seen by email or text [[10]](#references).

I did not find a reliable source for a single global figure on how often social engineering succeeds, so none is given.

## 1. Phishing

### Definition and how it works

**Phishing** is a social engineering technique in which a fraudulent message impersonates a trusted sender to push a recipient toward a harmful action. Typical goals include:

- revealing credentials or personal data;
- opening a malicious attachment;
- visiting a fraudulent website;
- approving a request;
- transferring money.

CISA's guidance describes phishing as often arriving by email or through websites that appear legitimate and ask for sensitive information [[1]](#references).

At a high level, a phishing attempt usually follows these stages:

1. **Research and targeting:** the attacker chooses recipients, sometimes gathering publicly available details about them.
2. **Lure creation:** the attacker prepares a message that appears legitimate, often with a sense of urgency.
3. **Delivery:** the message is sent by email, phone, text, or another channel.
4. **Victim action:** the recipient is led to click, enter information, approve a request, or send money.
5. **Exploitation:** the attacker uses the stolen credentials, gained access, or funds.

### Types of phishing

| Type | Definition | Delivery method | Typical target |
|---|---|---|---|
| Spear phishing | Tailored messages aimed at a specific person or group, using details that make the message credible | Usually email | A named individual or small team |
| Whaling | Targeted phishing aimed at senior executives or other high-authority individuals | Usually email, sometimes other channels | Executives, finance leaders, board members |
| Vishing | Phishing by voice call or voice message ("voice phishing") | Phone call or voicemail | Anyone reachable by phone, often help desk or finance staff |
| Smishing | Phishing by SMS or messaging apps ("SMS phishing") | Text message or messaging app | Individuals and employees on mobile devices |

General phishing is broad and sent to many people. The types above differ mainly in how personalized the message is and in the channel used. Whaling differs from spear phishing mainly in the seniority of its targets, and vishing and smishing differ from email phishing in delivery method. These categories overlap, and one attack may combine them. The case study below involves fraudulent emails, and the pretexting case in Section 2 combined voice calls with a fake website.

### Documented case study: business email compromise against two U.S. companies (2013 to 2015)

**What happened.** According to the U.S. Attorney's Office for the Southern District of New York, Evaldas Rimasauskas orchestrated a scheme from 2013 to 2015 that deceived two U.S.-based companies, described as a multinational technology company and a multinational online social media company, into wiring funds to bank accounts he controlled [[6]](#references). The press release does not name the victim companies, so this report does not either.

**How it worked.** The indictment alleges that he registered a company in Latvia with the same name as an Asian-based computer hardware manufacturer that regularly did business with the victims. Fraudulent phishing emails were then sent to employees and agents of the victim companies, directing that money owed to the real manufacturer be sent to the accounts of the lookalike company. The emails purported to come from employees of the manufacturer and were sent from accounts designed to appear authentic. Forged invoices, contracts, and letters were also submitted to banks to support the transfers [[6]](#references).

**Verified impact and outcome.**
- The victims transferred more than $100 million in total [[6]](#references).
- He was arrested by Lithuanian authorities in March 2017 and extradited to the United States in August 2017 [[6]](#references).
- He pleaded guilty to one count of wire fraud on March 20, 2019 [[6]](#references).

**Lessons for defenders.**
- **Analysis:** the attack exploited an existing business relationship and routine payment processes rather than a technical flaw. Both victims were large, sophisticated organizations, which shows that company size and technical maturity do not remove the risk.
- **Analysis:** changes to payment details deserve independent verification through a known contact channel, regardless of how legitimate the email looks.
- FBI data shows the wider pattern. Business email compromise was one of the costliest complaint categories in the 2024 IC3 report, at $2,770,151,146 in reported losses [[4]](#references).

### Prevention recommendations

1. **Deploy phishing-resistant multifactor authentication (MFA).**
   - *How it helps:* MFA requires more than a password. CISA states that phishing-resistant MFA, such as FIDO/WebAuthn, is the most secure form of MFA and that it strongly urges organizations to implement it [[9]](#references). Because it is bound to the legitimate website, a fake login page cannot easily reuse it.
   - *Limit:* weaker MFA, such as SMS codes or push approvals, can still be defeated by some phishing techniques, which is why CISA ranks methods by strength [[9]](#references).
2. **Filter email and authenticate your domain.**
   - *How it helps:* CISA recommends antivirus software, firewalls, and email filters to reduce some of this traffic [[1]](#references). **Analysis:** publishing and enforcing sender authentication records (SPF, DKIM, and DMARC) makes it harder to forge your own domain, and URL and attachment scanning can block known-bad content before delivery.
   - *Limit:* filters miss some messages, and lookalike domains that pass authentication can still be used.
3. **Require out-of-band verification for payment and banking changes.**
   - *How it helps:* the case study shows fraudulent payment instructions that appeared to come from a real supplier [[6]](#references). **Analysis:** confirming any change of bank details by calling a number already on file, and requiring two approvers above a set amount, interrupts this fraud without relying on anyone to spot a convincing email.
   - *Limit:* it works only if staff are supported in following the procedure, including when a request appears to come from an executive.
4. **Make reporting easy and provide role-based training.**
   - *How it helps:* the 2025 DBIR found that users with recent training reported simulated phishing emails at about 21%, against a base rate of about 5% [[2]](#references). A one-click report button and a quick response from the security team help the organization detect campaigns early. Training should match roles, for example finance staff learning about payment fraud and help desk staff learning about caller impersonation.
   - *Limit:* this figure comes from the DBIR's data on simulated phishing and does not mean training stops attacks. Training reduces risk but cannot be the only control.

## 2. Pretexting

### Definition and how it works

**Pretexting** is a social engineering tactic in which the attacker builds a trusted relationship through a made-up scenario or false identity. The aim is to persuade the target to disclose information, grant access, or take an action that compromises the organization [[10]](#references). The "pretext" is the cover story. It might be an IT technician, a vendor, an auditor, or a colleague with an urgent problem.

Common trust cues include:

- **Claimed authority:** posing as IT, a manager, or an official.
- **Familiarity:** using names, internal terms, or details that sound insider.
- **Urgency:** a deadline or a problem that must be solved now.
- **Plausible business context:** a request that fits the target's normal duties.

Pretexting often works through phone calls, but also by email and text [[10]](#references). CISA's guidance advises being suspicious of unsolicited calls or messages asking about employees or internal information, and verifying the identity of anyone who claims to represent a legitimate organization [[1]](#references).

### Documented case study: Twitter, July 14 to 15, 2020

**Background.** The New York State Department of Financial Services (NYDFS) investigated a July 2020 incident at Twitter. Its report states that on July 15, 2020, a 17-year-old hacker and accomplices breached Twitter's network and took control of dozens of accounts of high-profile users [[7]](#references).

**The false scenario.** The report says the attack began on the afternoon of July 14, 2020, when one or more attackers called several Twitter employees claiming to be from the IT department's help desk. They said they were responding to a problem the employee was having with Twitter's Virtual Private Network (VPN, a secure connection to the company network). VPN problems were common at Twitter after the shift to remote working. The attackers tried to direct the employee to a phishing website that looked identical to the real Twitter VPN login and used a similarly named domain [[7]](#references).

**What the attackers sought and obtained.**
- The attackers wanted employee credentials. As the employee entered them on the fake site, the attackers simultaneously entered them on the real site, which triggered a multifactor authentication request that some employees approved [[7]](#references).
- The report describes three phases: social engineering to gain network access, taking over accounts with desirable usernames and selling access, and taking over high-profile accounts for a bitcoin scam [[7]](#references).

**Verified outcome.**
- 130 Twitter accounts were compromised, and 45 were used to send tweets [[7]](#references).
- Twitter believed that for up to 36 of them, the attackers also accessed direct message inboxes [[7]](#references).
- The attackers stole approximately $118,000 worth of bitcoin [[7]](#references).
- Twitter severely limited or revoked employee access to internal systems during the response, which caused long delays in handling user account requests [[7]](#references).

**Overlap with other techniques.** This case combined pretexting (the fake help desk identity), vishing (the voice calls), and phishing (the lookalike login page). The report itself describes the use of "vishing" [[7]](#references).

**Lessons.**
- The report notes the attackers used basic techniques "more akin to those of a traditional scam artist" [[7]](#references). **Analysis:** the scenario was believable because it matched real working conditions, namely remote work and frequent VPN issues. Employees were responding to a plausible problem, so the lesson concerns process design, not individual carelessness.
- **Analysis:** a push-style MFA approval can be undermined if the attacker is in real time relaying a login, which supports using phishing-resistant MFA [[9]](#references).

### Prevention measures

1. **Verify requests through a known, independent channel.** Hang up and call back using a number from the company directory, not one supplied by the caller. CISA advises verifying the identity of anyone claiming to be from a legitimate organization directly with that organization [[1]](#references). In the Twitter case, a call-back to the real help desk would have tested the caller's claim.
2. **Limit access to sensitive information and systems.** CISA advises not disclosing personal or organizational information, including structure or networks, unless you are certain of a person's authority to have it [[1]](#references). **Analysis:** least-privilege access, where staff have only the access their role needs, limits how much an attacker gains if one person is deceived. Help desk staff should also not be able to reset high-value access without extra checks.
3. **Require approval for sensitive or unusual requests.** **Analysis:** a second approver or a ticket-based workflow for credential resets, access grants, and payment changes removes the burden of judgment from a single person under pressure. Staff should be explicitly allowed to say no or to slow a request down, even when the requester claims seniority.

## 3. Baiting

### Definition and how it works

**Baiting** is a social engineering technique that uses an appealing offer, object, or opportunity to tempt someone into an unsafe action. It exploits curiosity, greed, or helpfulness.

- **Physical baiting:** a storage device such as a USB drive is left where someone is likely to find it, in the hope that the finder will connect it to a computer. Connecting unknown media can expose a system to malicious software.
- **Digital baiting:** desirable-looking content such as a fake software download, a deceptive offer, or a file claiming to contain popular media. Opening or installing it can lead to malware or credential theft.

The risk in both forms is that the victim performs the action voluntarily, so some defenses that depend on spotting a suspicious message may not trigger. This report does not describe how to build or deploy bait.

### Documented case study: the USB drop experiment (2016)

**Important distinction:** this is a controlled research experiment, not a confirmed criminal incident.

Researchers from the University of Illinois and Google conducted a study published in IEEE Security and Privacy in 2016. They dropped 297 USB flash drives on a large university campus to test the belief that people will plug in drives they find [[8]](#references). According to the study abstract:

- The attack was effective, with an estimated success rate of 45% to 98% [[8]](#references).
- The first drive was connected in less than six minutes [[8]](#references).
- A drive's appearance did not increase its success [[8]](#references).
- Users connected the drives with the altruistic intention of finding the owner [[8]](#references).
- The researchers describe these individuals as not technically incompetent, but typical community members who appear to take more recreational risks than their peers [[8]](#references).

**Limits of the findings.** The study describes one campus population, so its numbers should not be assumed to apply to every workplace. It shows that well-intentioned behavior, not ignorance, drove the result, which is why warning people to be careful is not enough on its own.

### Prevention measures

1. **Control removable media technically.**
   - *Purpose:* disable or restrict USB storage on managed devices, or allow only approved, encrypted devices, so a found drive cannot simply be used.
   - *Limit:* it can disrupt legitimate workflows and needs exceptions, and unmanaged personal devices are outside its reach.
2. **Give people a safe way to handle found devices.**
   - *Purpose:* since finders often act to help the owner [[8]](#references), provide an easy alternative such as handing it to security or IT, who can inspect it on an isolated system. Staff should never plug it into a work computer.
   - *Limit:* it requires clear guidance and a visible reporting point to work.
3. **Use approved software sources and endpoint protection.**
   - *Purpose:* restrict installs to a vetted software catalog and run endpoint protection that scans downloads and removable media. CISA advises maintaining antivirus software and firewalls [[1]](#references), which helps against digital bait.
   - *Limit:* security software can miss new threats, so it supports but does not replace safe habits. User education should cover that "free" or unusually attractive downloads can carry risk.

## 4. Quid Pro Quo

**Quid pro quo** (Latin for "something for something") is a social engineering approach in which the attacker offers a service, benefit, or assistance in exchange for information or access. Unlike baiting, which dangles an item, quid pro quo involves a reciprocal exchange: help or a reward in return for cooperation.

**Realistic high-level example.** An attacker phones employees at random, claims to be from IT support, and offers to fix a slow computer or a login problem. In exchange, the "technician" asks the employee to disclose a password, a verification code, or to approve a remote access session.

**Psychological lever.** The main levers are **reciprocity** (people feel obliged to cooperate with someone who is helping them) and **helpfulness or relief**, since a person with a real, annoying problem is glad to have it solved. **Analysis:** the Twitter case in Section 2 has a similar structure, because the caller offered to resolve a genuine, common VPN problem [[7]](#references). That case is more precisely classed as pretexting, and the categories overlap. I did not find a widely documented incident that is cleanly labeled quid pro quo by a primary source, so none is presented.

**Prevention measures.**
- **Verify support staff.** Treat unsolicited offers of help as suspicious. Confirm the person's identity with the company directly [[1]](#references), and ask for a ticket number from your own help desk system.
- **Use official support channels only.** Start support requests yourself through the internal ticketing system, phone number, or portal. **Analysis:** organizations can publish how real support will and will not contact staff.
- **Never share passwords or authentication codes.** Legitimate support does not need your password or a one-time code. CISA advises not providing personal or organizational information unless you are certain of the person's authority [[1]](#references). **Analysis:** where possible, adopt phishing-resistant MFA so a code is not available to hand over [[9]](#references).
- **Restrict remote access tools.** **Analysis:** allow only approved remote support software, so an employee cannot be talked into installing one.

## Comparison Table

| Attack type | Primary target | Psychological lever exploited | Typical delivery method | Best countermeasure |
|---|---|---|---|---|
| Phishing (including spear phishing, whaling, vishing, smishing) | Employees, executives, finance staff, general users | Urgency, fear, authority, trust | Email, phone, SMS, fraudulent websites | Phishing-resistant MFA, plus filtering, payment verification, and reporting [[9]](#references) |
| Pretexting | Help desk, finance, administrators, anyone with access or information | Authority, familiarity, plausibility, urgency | Phone calls, email, text, in person [[10]](#references) | Call-back verification through a known channel, plus approval for sensitive requests |
| Baiting | Curious or helpful individuals; anyone who may find media or download files | Curiosity, helpfulness, reward | Dropped USB drives, fake downloads, deceptive offers [[8]](#references) | Removable media controls and approved software sources |
| Quid pro quo | Staff with a real or perceived technical problem | Reciprocity, helpfulness | Unsolicited calls or messages offering support | Verify support through official channels; never share credentials or codes |

Attack types overlap. The Twitter case combined pretexting, vishing, and phishing [[7]](#references), and the payment fraud case combined phishing and impersonation [[6]](#references). The best countermeasure listed is the most important single control for each type and works best alongside the others.

## Organisational Recommendations

### Five-point employee security awareness training checklist

1. **Recognize suspicious requests.** Staff can name the common signs: unexpected requests, pressure to act immediately, requests to bypass normal process, and mismatched sender details. *Measure:* the percentage of staff who pass a short scenario quiz each year.
2. **Verify identities through trusted channels.** Staff know how to confirm a caller or sender through a directory number or ticket system, and how to check payment changes out of band. *Measure:* the share of payment-change or credential-reset requests that follow the verification step, checked by audit.
3. **Report suspected attacks.** Staff know the one-click or one-call method for reporting, and that good-faith reports are never punished. *Measure:* reporting rate in simulated exercises and time from report to response. The 2025 DBIR reported about 21% for recently trained users versus about 5% as a base rate in its dataset [[2]](#references).
4. **Handle links and attachments safely.** Staff avoid unexpected attachments, check links before clicking, use only approved software sources, and hand over found USB drives to security instead of plugging them in [[1]](#references)[[8]](#references). *Measure:* the click rate on simulated lures and the number of unapproved device or software events detected.
5. **Protect credentials and authentication codes.** Staff never share passwords or one-time codes, and understand why phishing-resistant MFA is preferred [[9]](#references). *Measure:* the percentage of accounts protected with phishing-resistant MFA, and the number of credential-sharing incidents.

### Reinforcing the training

- **Reporting process:** provide a simple, no-blame way to report, and give feedback to reporters so that reporting feels worthwhile.
- **Periodic exercises:** run simulated phishing, vishing, and found-USB exercises on a schedule, and use the results to improve training and controls, not to single out individuals.
- **Role-based content:** give finance, help desk, executives, and administrators scenarios that match their actual risks.
- **Repeat and refresh:** because the DBIR's training result relates to *recent* training [[2]](#references), short, frequent refreshers are likely to be more useful than one annual session. This is an analysis based on that finding.

## Conclusion

Social engineering succeeds because it exploits normal human traits such as trust, helpfulness, and responsiveness, so no single employee habit or tool can stop it. The strongest defense combines employee practices, such as verifying requests and reporting suspicious contact, with organizational controls that make safe behavior the easy default. Examples include phishing-resistant MFA, out-of-band payment verification, least-privilege access, and removable media policies. Organizations should design processes so that one deceived person cannot cause serious harm, and should not place the full burden on individuals.

## References

1. Cybersecurity and Infrastructure Security Agency (CISA). "Avoiding Social Engineering and Phishing Attacks." Published February 1, 2021 (archived content). https://www.cisa.gov/news-events/news/avoiding-social-engineering-and-phishing-attacks
2. Verizon. "2025 Data Breach Investigations Report: Summary of findings" (excerpt hosted by New York State Office of Information Technology Services). 2025. https://its.ny.gov/system/files/documents/2025/06/maguire-verizon.pdf
3. DomainTools. "Reflections on the 2025 Verizon DBIR." April 23, 2025. https://www.domaintools.com/blog/reflections-2025-verizon-dbir
4. Federal Bureau of Investigation, Internet Crime Complaint Center (IC3). "2024 IC3 Annual Report." April 2025. https://www.ic3.gov/AnnualReport/Reports/2024_IC3Report.pdf
5. Federal Bureau of Investigation. "FBI Releases Annual Internet Crime Report." April 23, 2025. https://www.fbi.gov/news/press-releases/fbi-releases-annual-internet-crime-report
6. U.S. Attorney's Office, Southern District of New York, U.S. Department of Justice. "Lithuanian Man Pleads Guilty To Wire Fraud For Theft Of Over $100 Million In Fraudulent Business Email Compromise Scheme." March 20, 2019. https://www.justice.gov/usao-sdny/pr/lithuanian-man-pleads-guilty-wire-fraud-theft-over-100-million-fraudulent-business
7. New York State Department of Financial Services. "Twitter Investigation Report: A Report on Investigation of Twitter's July 15, 2020 Cybersecurity Incident and the Implications for Election Security." Issued October 2020. https://www.dfs.ny.gov/system/files/documents/2026/07/Twitter-Investigation-Report.pdf
8. Tischer, M., Durumeric, Z., Foster, S., Duan, S., Mori, A., Bursztein, E., and Bailey, M. "Users Really Do Plug in USB Drives They Find." IEEE Security and Privacy, 2016. https://research.google/pubs/users-really-do-plug-in-usb-drives-they-find/
9. Cybersecurity and Infrastructure Security Agency (CISA). "Implementing Phishing-Resistant MFA" (fact sheet). October 2022. https://www.cisa.gov/sites/default/files/2023-01/fact-sheet-implementing-phishing-resistant-mfa-508c.pdf
10. Verizon. "2026 Data Breach Investigations Report: Executive Summary." 2026. https://www.verizon.com/business/resources/executivebriefs/2026-dbir-executive-summary.pdf
