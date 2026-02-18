# REPO Ensures Public Ownership Act (REPO Act)
(Amended and Restated Draft – Final Version)

## Section 1. Short Title
This Act may be cited as the “REPO Act,” meaning the “REPO Ensures Public Ownership Act.”

## Section 2. Findings and Purpose
Congress finds that software, firmware, digitally controlled devices, and other covered technologies form critical infrastructure for the economy, security, education, and daily life. Congress finds that abandonment, forced obsolescence, and enclosure of legacy systems impose major costs on the public through waste, downtime, insecurity, and rip-and-replace procurement. Congress finds that preservation, repair, and interoperability improve resilience and reduce security risk. Congress finds that commercial reuse of commons-derived projects can accelerate innovation, but chronic underfunding of upstream projects degrades maintenance and security. Congress recognizes patents, copyrights, and similar protections as temporary incentives granted to promote innovation and public benefit, not perpetual monopolies. Congress enacts this Act to ensure continuity, lawful preservation, repair, interoperability, modernization, and eventual commons reentry of abandoned, sunset, or commercially exploited forks, while sustaining upstream projects through predictable, non-extractive stewardship compensation.

Commons Pool returns are published under permissive terms so that GPL-family and BSD-family projects may both borrow from the Pool and from each other without license incompatibility.

## Section 3. Definitions
3.1. Covered Technology. Any invention, process, machine, manufacture, composition of matter, or improvement thereof that is subject to patent, copyright, or trade secret protection under United States law, including mechanical systems, biotechnological innovations, and hardware-software integrations.

3.2. Covered Digital System. Any software, operating system, application, middleware, driver, firmware, embedded code, cloud-control plane component, or digital control logic used in commerce, public services, infrastructure, or consumer devices. Covered Digital Systems are a subset of Covered Technology.

3.3. Covered Device. Any product that relies on software or firmware for material functionality, including computers, phones, routers, vehicles, medical devices, industrial equipment, consumer appliances, and IoT devices. Covered Devices are a subset of Covered Technology.

3.4. Support. Provision of security updates, critical bug fixes, availability of essential activation or authentication services, and access to essential installation media or recovery mechanisms.

3.5. Security Maintenance. Regular vulnerability triage and patching, publication of security advisories, and provision of mitigations for known critical issues.

3.6. Commercial Sunset. A status in which a Covered Technology no longer receives Support or Security Maintenance, or where a controlling entity ceases ordinary distribution or availability and treats the technology as discontinued, while users continue to rely on it.

3.7. Meaningful Update. A substantive improvement to functionality, security posture, performance, features, or architecture. Cosmetic changes, branding changes, icon or theme changes, compliance-only changes, or changes that do not materially improve function or security do not qualify.

3.8. Abandoned. A status in which (A) Commercial Sunset persists for the applicable Abandonment period specified in Section 6 without a reasonable continuity path, and (B) the controlling entity does not provide a reasonable continuity path that preserves user access, functionality, and security without coercive replacement.

3.9. Reasonable Continuity Path. A documented path that preserves ordinary operation, installation, recovery, and security for lawful users on fair, reasonable, and nondiscriminatory terms, without coercive replacement or forced rip-and-replace.

3.10. Hoarding. Withholding commercialization, maintenance, meaningful development investment, or public access to Covered Technology primarily for anti-competitive purposes, including patent ambushing or rent-seeking enclosure.

3.11. Enclosure. Converting public-domain, commons-derived, or commons-compatible works into proprietary silos without reciprocal benefits required by this Act, including evasion of return obligations or sabotage of interoperability.

3.12. Covered Commons Project. A project, work, or codebase that is public domain or designated commons-compatible by the Registry, including commons-compatible open-source works and registry-designated works, as further defined in Title I.

3.13. Commons Registry. The public registry established by Section 4.

3.14. Commons Pool. The deposit and publication infrastructure administered under this Act for public access, archival preservation, and continuity.

3.15. Qualified Custodian. A public archive, library, university, museum, nonprofit, standards body, or other entity approved by the Registry to hold, preserve, verify, and publish deposits in trust for the public.

3.16. Complete Corresponding Source. The preferred form for making modifications, including source code, build scripts, dependency manifests, configuration, and interface documentation reasonably necessary to reproduce the functioning binary or firmware form, subject to lawful exceptions for third-party secrets that cannot be disclosed.

3.17. Controlling Entity. Any person or entity that controls or can materially control distribution, licensing, activation/authentication, update delivery, security maintenance, repair restrictions, or access to essential operation of a Covered Technology (including affiliates/contractors/service providers).

3.18. Vital Commercial Use. Ongoing significant revenue generation or essential dependency for the controlling entity’s economic survival, shown by verifiable records; licensing revenue from legacy installations alone does not qualify if there is no meaningful development investment.

3.19. IPSO. IPSO stands for IPSO Prevents Software Obsolescence, the independent public agency established under Section 18 to administer, implement, and enforce this Act.

## Section 4. Establishment of the Commons Registry and Commons Pool
This Act establishes a Commons Registry as the official federal index for deposits, elections, notices, escrows, deadlines, and compliance under this Act. The Registry shall designate and maintain the Commons Pool, which may include one or more public repositories and archival mirrors operated by Qualified Custodians. The Registry shall publish public metadata for each deposit, including version identifiers, First Use dates where applicable, return deadlines, and compliance status. The Registry shall maintain integrity controls, cryptographic hashing, and tamper-evident logs for deposit verification.

## Section 5. Qualified Custodians and Public-Trust Duties
The Registry shall approve Qualified Custodians based on technical capacity, continuity planning, transparency, and public access commitments. Each Qualified Custodian shall act in a public-trust capacity and shall not impose tollgates, discriminatory access rules, or restrictive terms that defeat the Act’s purposes. The Registry may revoke custodian status upon documented breach of public-trust duties.

## Section 6. Commercial Sunset and Abandonment Triggers
6.1. Commercial Sunset. A Covered Technology enters Commercial Sunset when a controlling entity ceases Support or Security Maintenance, withdraws essential access needed for ordinary operation, installation, recovery, or continued use, or otherwise treats the technology as discontinued while a substantial user base continues to rely on it.

6.2. Abandonment Periods. Unless adjusted under Section 18, Abandoned status occurs when Commercial Sunset persists without a reasonable continuity path for the following continuous periods:
  (a) Covered Digital Systems and firmware: twenty-four (24) months.
  (b) Embedded consumer electronics and networked devices: thirty-six (36) months.
  (c) Slow-evolving mechanical or durable-goods technologies: ten (10) years, provided that the controlling entity proves Vital Commercial Use under Section 18. If Vital Commercial Use is not proven, the default period is seven (7) years.

6.3. Scale-and-Harm Floor. Regardless of category, Abandoned status may be declared upon petition if (A) no Meaningful Update occurs during the applicable period, and (B) any of the following is shown by a preponderance of evidence: (i) the user base exceeds 100,000 users or installations; (ii) the technology is inextricably tied to abandoned hardware or components such that continued lawful use becomes impracticable; or (iii) continued enclosure creates material public harm, including safety, security, or critical-infrastructure risk.

6.4. No Cosmetic Avoidance. Cosmetic changes or nominal releases intended primarily to reset clocks or evade this Section shall not defeat Abandoned status and shall constitute Hoarding or Enclosure.

6.5. Outer Cap on Digital Enclosure.
Notwithstanding any other provision of this Act, including extensions under Section 9.2 or claims of Vital Commercial Use, Support, or Security Maintenance:
(a) For any Covered Digital System (including all discrete versions, releases, builds, or materially distinct iterations thereof), the controlling entity shall deposit Complete Corresponding Source, related documentation, drivers, interface specifications, and any accumulated design materials into Registry escrow or the Commons Pool no later than thirty (30) years after the date of first commercial release, first public distribution, or first deployment to end-users of that specific version or iteration (the "Trigger Date").
(b) The thirty-year period is calculated per Returned Version or discrete release, as defined in Section 9A.2(d) and IPSO rule, to prevent evasion through continuous minor updates or rebranding of the same codebase.
(c) No extension, deferral, or claim of ongoing development shall delay this mandatory deposit and release. Upon the 30-year anniversary of the Trigger Date, IPSO shall automatically release the deposited materials to the Commons Pool under the terms of Section 9A.6 (permissive baseline), unless a court-ordered stay is in effect.
(d) For embedded software inseparable from long-lived, safety-regulated hardware systems (e.g., certain medical or industrial controls), IPSO may by notice-and-comment rulemaking establish a narrowly tailored cap of up to forty (40) years, but only upon specific findings of unavoidable safety interdependence and with mandatory interim public disclosure of interface documentation sufficient for independent repair, maintenance, and security mitigation after twenty (20) years.
(e) Transition for Pre-Enactment Versions. For Covered Digital Systems first released before the effective date of this Act, the Trigger Date shall be deemed the earlier of (i) the actual first release date or (ii) the effective date plus one hundred eighty (180) days. Deposits for versions reaching or exceeding thirty (30) years by the effective date shall be due within twelve (12) months of enactment, with IPSO providing compliance guidance.

## Section 7. Protected Acts Upon Sunset or Abandonment
Upon Commercial Sunset, and especially upon Abandoned status, any lawful owner, lawful user, or Qualified Custodian may engage in acts necessary for continuity and safety, including preservation, archival copying, format shifting, emulation, virtualization, interoperability work, reverse engineering for compatibility, and security testing. Upon Abandoned status, lawful owners, lawful users, and Qualified Custodians may bypass access controls solely to the extent necessary to restore operation, preserve access, repair devices, maintain interoperability, mitigate security vulnerabilities, or perform lawful modifications. This Section does not authorize fraud, deception, trademark misuse, or misrepresentation of origin.

## Section 8. Non-Interference and Anti-Sabotage Rules
No controlling entity may intentionally impair, disable, or degrade a Covered Technology after Commercial Sunset for the purpose of coercing replacement, preventing preservation, or defeating interoperability. No controlling entity may use remote disabling, parts pairing, server-side refusal, activation revocation, license-key revocation, or similar mechanisms to prevent lawful repair, lawful continued use, lawful preservation, or lawful modification protected by this Act. Any private term that purports to waive or nullify protected acts after Commercial Sunset is void to that extent.

## Section 9. Deposit and Release Duties for Abandoned Technology
9.1. Deposit. Upon Abandoned status, the controlling entity shall, within twelve (12) months, deposit into escrow administered by the Registry or a Qualified Custodian the Complete Corresponding Source for the last supported release, plus sufficient interface documentation, specifications, and design documentation reasonably necessary to permit maintenance, repair, interoperability, and security maintenance.

9.2. Release. The Registry shall release the escrow to the Commons Pool after a five (5) year delay from the date of Abandoned status unless the controlling entity resumes Support and Security Maintenance on fair, reasonable, and nondiscriminatory terms. If the controlling entity resumes Support and Security Maintenance, the Registry may extend the escrow seal for so long as Support and Security Maintenance continue, but the Registry may not extend the seal beyond a maximum total of ten (10) years from Abandoned status, except that the Outer Cap in Section 6.5 controls for Covered Digital Systems.

9.3. No Withholding by Label. Where source disclosure is impossible due to narrow third-party restrictions, the controlling entity shall provide substitute interface documentation and functional stubs sufficient to enable interoperability and continuity to the maximum extent practicable. The controlling entity bears the burden to show good-faith efforts to obtain permissions.

## Section 9A. Compulsory Borrow-and-Return License; License Supremacy; Rolling Return
[Note: Full text of Section 9A is included in the original document. It establishes the 10-year proprietary fork deferral, rolling return obligation, anti-evasion rules, and permissive Commons Pool release. Key points include: compulsory statutory license for borrowing from commons projects, mandatory return of each version after 10 years, audit authority, handling of third-party components, and penalties for evasion.]

## Section 10. Hardware Continuity and Repair Rights
A lawful owner of a Covered Device retains the right to maintain, repair, modify, and sustain that device for its useful life. Upon Commercial Sunset, a controlling entity shall not enforce parts pairing or remote authorization requirements that prevent third-party repair or component replacement. Upon Abandoned status, the controlling entity shall not enforce technical or contractual measures that prevent independent firmware restoration, operation of replacement components, or continued lawful use.

## Section 10A. Rights to Replicate and Revive Abandoned Hardware Designs
Upon Abandoned status, or upon expiration or lapse of lawful exclusivity, lawful owners, lawful users, and Qualified Custodians may replicate, reverse engineer, modify, or revive the design, specifications, interfaces, and compatible parts of Covered Devices and other Covered Technology for personal or commercial use, provided that (a) no protected trademark, logo, or branding is used in a manner likely to cause consumer confusion; (b) the product is clearly labeled as a replica, compatible part, or revived design; and (c) generally applicable safety, environmental, and emissions standards are met. No controlling entity may use intellectual property claims to impose perpetual post-sale control over functional form, repair, or compatibility after Abandoned status or expiration of exclusivity.

## Section 11. Title I — Commons Fork Deferral, Rolling Return, and Stewardship Compensation
11.1. Incorporation. Title I governs the ten-year proprietary fork deferral right for Covered Commons Projects, the rolling return obligation for each fork version, Related Code anti-evasion rules, escrow-of-source enforcement, and stewardship compensation requirements.

11.2. Stewardship Compensation Process. Project stewards and controlling entities shall negotiate a stewardship compensation agreement through Agency mediation under Section 18. If the parties fail to reach agreement within ninety (90) days of notice, a default rate applies as follows: not less than one percent (1%) of profits reasonably attributable to the forked work, and not more than five percent (5%), as determined by benchmarks and rules published by the Agency. The Agency may adjust within these bounds based on project size, demonstrated maintenance burden, and proportionality.

11.3. Anti-Evasion. Underreporting profits, sham accounting, artificial fragmentation, or related-party arrangements intended to evade compensation or return obligations constitute Material Noncompliance.

11.4. Stagnation Adjustment. If the Agency finds by clear and convincing evidence that a controlling entity has engaged in Hoarding, Enclosure, or cosmetic avoidance to defeat Abandonment triggers, the Agency may reduce or waive compensation otherwise due for the affected period and may accelerate release deadlines.

11.5. Remedies. Upon Material Noncompliance, the court shall apply automatic reversion remedies defined in Title I, including mandatory return of related code to the Commons Pool, in addition to any other remedies.

## Section 12. Transparency, Verification, and Security Integrity
The Registry shall publish compliance dashboards and deadline schedules for notices, escrow deposits, and returns. The Registry shall maintain a verification process for deposits and returns, including reproducibility checks, build validation where practicable, and integrity hashing. The Registry shall maintain a confidential channel for reporting evasion, incomplete deposits, sabotage, or false updates. The Registry may conduct compliance audits, subject to protective orders for true trade secrets during deferral or escrow periods, but no protective order may delay statutory deadlines.

## Section 13. Enforcement, Remedies, and Standing
The Attorney General, the Registry, the Agency, any Qualified Custodian, any project steward, and any person materially harmed by a violation may bring a civil action to enforce this Act. A court may grant injunctive relief, declaratory relief, damages, civil penalties, and fee shifting. A court may order specific performance for deposit, escrow, return, and non-interference obligations. Civil penalties for willful evasion, sabotage, or concealment may include fines up to ten percent (10%) of annual domestic revenue for severe or repeated violations, in addition to other remedies.

## Section 14. Preemption of Conflicting Terms; Limited Preemption of State Law
This Act preempts private contract terms, EULAs, and technical restrictions to the extent they conflict with protected acts, deposit duties, non-interference rules, or return obligations. This Act does not broadly preempt state consumer protection, warranty, unfair practices, or repair laws, and it does not reduce any stronger state protections. Where a conflict exists, the stronger protection for lawful owners, lawful users, repair, preservation, and interoperability controls.

## Section 15. Relationship to Copyright, Anti-Circumvention, and Trade Secret Claims
15.1. Authorization. This Act creates lawful authorization for the protected acts in Section 7, the deposit duties in Section 9, and the return obligations in Title I.

15.2. Permanent Anti-Circumvention Exemption. Notwithstanding any other provision of law, including 17 U.S.C. § 1201, no person may use anti-circumvention or access-control claims to defeat protected acts under this Act, including diagnosis, maintenance, repair, modification (including lawful mods and ROM hacks), preservation, emulation, interoperability, and security research, provided that no fraud or misrepresentation occurs.

15.3. Trade Secrets. This Act does not require disclosure of a third party’s true trade secrets that the controlling entity does not own. If a controlling entity withholds materials it controls by invoking trade secret, the Agency or Registry may treat that conduct as noncompliance. Substitute documentation and functional stubs shall be provided as required by Section 9.3.

## Section 16. Severability
If a court holds any provision of this Act invalid, the remaining provisions shall remain in effect.

## Section 17. Effective Date and Transition Rules
This Act takes effect one hundred eighty (180) days after enactment. The Registry and Agency shall stand up initial operations and publish implementing schedules within that period. For non-digital Covered Technology categories under Section 6.2(b)–(c), enforcement may be phased in over three hundred sixty (360) days if the Agency finds that additional rulemaking is necessary for fair administration. For existing systems already in Commercial Sunset on the effective date, the Registry shall treat the effective date as the start date for measuring Abandonment unless public evidence demonstrates an earlier sunset date, in which case the Registry may credit that earlier date to avoid rewarding delay.

## Section 18. Establishment of the IPSO Prevents Software Obsolescence
18.1. Establishment. There is established within the Executive Branch a Technology Stewardship Agency (IPSO Prevents Software Obsolescence), housed within the Department of Commerce or the United States Patent and Trademark Office, to administer standards and adjudicatory functions under this Act.

18.2. Board. The Agency shall be governed by a Board of not fewer than nine (9) and not more than fifteen (15) members appointed by the President with advice and consent of the Senate, with staggered terms and term limits. The Board shall include: (a) representatives from commons and open-source stewardship organizations; (b) representatives from proprietary and closed-source industry; and (c) neutral experts, including academics and consumer advocates. No category shall hold more than one-third (1/3) of seats.

18.3. Duties. The Agency shall: (a) set and update category standards for Abandonment periods, Meaningful Update criteria, and evidentiary thresholds; (b) adjudicate petitions under Section 19; (c) mediate and determine stewardship compensation disputes under Section 11.2; (d) audit compliance and investigate Hoarding, Enclosure, sabotage, and false updates; (e) impose administrative penalties as authorized by this Act; and (f) publish benchmark data, rules, and annual reports. (g) Publish and maintain a public database of Trigger Dates for major Covered Digital Systems to facilitate compliance and petitions.

18.4. Rulemaking. The Agency shall conduct notice-and-comment rulemaking for standards and thresholds. All rules, datasets, and benchmarks used for determinations under this Act shall be public records, except for narrowly tailored redactions of true trade secrets under protective order.

## Section 19. Petition Process for Acceleration and Relief
19.1. Standing. Any lawful user, owner, project steward, Qualified Custodian, or entity materially harmed by abandonment, enclosure, insecurity, or coercive replacement has standing to petition the Agency or Registry for accelerated Abandoned status, enforcement, or relief.

19.2. Grounds. Grounds include public harm, critical-infrastructure risk, demonstrable Hoarding or Enclosure, or inextricable ties to abandoned hardware or components.

19.3. Decision Timeline. The Agency shall decide petitions within ninety (90) days of a complete filing, may compel production of relevant records subject to protective orders, and shall issue written findings.

19.4. Effect. If granted, escrow, deposit, and release schedules accelerate to the minimum periods consistent with due process, including possible acceleration of the twelve (12) month deposit deadline to six (6) months where imminent security or safety risk is shown.

19.5. Judicial Review. Final Agency decisions are subject to review in federal court under an expedited schedule.

## Section 20. Funding Mechanisms
20.1. Fees. The Agency and Registry may collect reasonable annual fees from controlling entities for registrations, fork notices, and large-scale commercial borrowing, scaled by revenue, users, or installations, and modeled on maintenance-fee structures, with exemptions or reductions for small entities as defined by rule.

20.2. Penalties. Civil and administrative penalties collected under this Act shall be allocated fifty percent (50%) to operations and fifty percent (50%) to the Commons Pool, Qualified Custodian support, and upstream stewardship grants, as appropriated by Congress.

20.3. Appropriations and Donations. Congress may appropriate baseline funding. The Agency may accept donations or sponsorships only under transparent rules that prevent conflicts of interest and that do not condition enforcement decisions.

## Section 21. Anti-Rent-Seeking Safeguards
21.1. Post-Sunset Coercion Prohibited. After Commercial Sunset, a controlling entity shall not use license enforcement, key revocation, account bans, or access withdrawals as a primary mechanism to coerce rip-and-replace where the technology receives no Support or Security Maintenance.

21.2. Unfair Enclosure. The Agency may investigate and penalize rent-seeking enclosure, including extracting ongoing licensing revenue from stagnant or sunset technology while withholding meaningful maintenance or a reasonable continuity path.

21.3. Remedies. Upon a finding of willful rent-seeking enclosure, the Agency may order accelerated Abandoned status, reduced or waived deferral periods where consistent with Title I, and additional penalties as authorized.