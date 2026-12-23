# Identity schema for Universal Participant Identity, version 0.2

**Status:** draft, version 0.2, December 2026, open to comment.
**Defines:** the fields of the badge, the statements in the folder, deals, consents, provenance records and log entries that version 2 of the paper *Universal Participant Identity for the Autonomous Economy* describes ([doi.org/10.5281/zenodo.22867376](https://doi.org/10.5281/zenodo.22867376), which opens the newest version). In this document, "the paper" means that version, and a number such as 5.4.8 is a section of it.
**Replaces:** version 0.1 of the schema, which is superseded.

## 1. What this document fixes

Section 5.4.8 of the paper separates meaning from packaging. An implementing schema fixes the meaning of every field: what it asserts, who may sign it, and how a verifier checks it. Each profile names one encoding that every verifier must read for each artifact, and admits others only as bindings of the same meaning. This document and the JSON Schema files beside it are that schema for version 2 of the paper.

The paper governs. Every field below points to the section, requirement or appendix that fixes its meaning, and where this document and the paper differ, the paper's text applies. How a relying party checks a full set of statements together is specified in Appendix E of the paper, the joint verification profile, and the person profile's added steps in Appendix G. This document points to those steps and does not repeat them.

Three things are marked in the text:

- **(default)**: a value a country or a sector may replace by publishing its own profile, as Appendices E and G allow;
- **(proposed)**: a byte layout or encoding this draft proposes where the paper fixes the function but not the layout; it is open to comment and may change in a later version;
- **(open)**: something this draft does not yet fix.

The JSON Schema files use draft 2020-12. Their `$id` values and the statement types (`vct`) use the base `https://raw.githubusercontent.com/scarpprotocol/identity-schema/main/v0.2/`, which is the address of this folder in the repository. The addresses of the schema files open the files. The statement types are identifiers only, and no file stands at their addresses.

## 2. The artifacts and how each is encoded

Table 10 of the paper names the encoding every verifier reads. This schema follows it.

| Artifact | Every verifier reads | Also admitted | Here |
|---|---|---|---|
| The badge; certificates for anchor, minting and certifying keys | X.509 (RFC 5280) | A KERI identifier in place of an organization's anchor key | Sections 3 and 4 |
| The declaration on each request | An HTTP message signature (RFC 9421) | None | Section 5 |
| Statements in the folder | SD-JWT verifiable credentials | Authentic chained data containers, with each statement's freshness stated (open: a binding of the same meaning) | Section 6; `schemas/statements/` |
| A person's verification by an identity office | An SD-JWT verifiable credential | A mobile document (ISO/IEC 18013-5) | Not defined here: it is the identity office's own credential |
| Status | Token status lists | Certificate revocation lists | Section 9 |
| Status changes pushed to organizations' subscribers | Shared Signals and CAEP | | Section 9 |
| The log | Logs built as for certificates, with signed checkpoints and witness cosignatures | | Section 10; `schemas/log/` |
| Trusted time | RFC 3161 timestamps | Qualified timestamps | Sections 7 and 8 |
| Deals | SHA-256 over the deal in the JSON Canonicalization Scheme (RFC 8785) | | Section 7; `schemas/acts/` |
| Nicknames and sealed codes | A keyed hash of the site's origin; a hash of the enrollment number with a 512-bit salt; both with SHA-256 | | Section 11 |
| Organizations and their officers' roles | The LEI in X.509 certificates (ISO 17442-2) and in chained credentials (ISO 17442-3); official organizational roles (ISO 5009) | | Sections 3 and 6 |

No service converts one authority's statement into another format and signs it again in its own name. Converters forward, and issuers sign (5.4.8).

## 3. The badge

The badge is an X.509 certificate, valid for about a day, that certifies one badge key and states the facts the door needs (3.8; 5.4.1). The operator mints it with a minting key the certification authority certified (5.4.3). A badge opens no account and commits nothing. Badges are not logged, because a badge is useless unless a logged minting certificate backs it (5.4.6).

| Field | Meaning | Source | Candidate encoding |
|---|---|---|---|
| Badge key | The key the badge certifies; it signs only the declaration and its own certificate request | 3.4; Table 8 | subjectPublicKeyInfo |
| Serial number and start of validity | Chosen at random, so that a person's badges cannot be linked through numbering or a shared moment of minting | 5.4.1; Appendix G.4 | serialNumber; notBefore |
| Validity | About a day | 5.4.1 | notAfter |
| Class | The participant's class (requirement 1), marked as the operator's declaration | Requirement 1 | Extension (open: identifier not yet assigned) |
| Principal kind | Organization or person, established by the certification authority at enrollment | Requirement 1 | Extension (open) |
| Face | For a person: private or trader | Requirement 1; 5.6 | Extension (open) |
| Operator | Who runs the participant and is named on every request | 3.4; requirement 9 | Extension (open) |
| Organization's legal name, registry identifier and country | For an organization's agent | 3.8; 5.5 | organizationName; organizationIdentifier; countryName (open: the identifier's semantics) |
| LEI | Where the organization has one | 5.5; Table 10 | ISO 17442-2 |
| Nickname for the site | For a person's agent: a nickname that only this site sees (Section 11) | 3.8; Appendix G.4 | pseudonym |
| Site | For a person's agent: the origin the badge was minted for. A badge minted for another origin fails | Requirement 9; Appendix E.4 | Extension (open) |
| Trading mark | Where the person trades | 3.8; Appendix G.4 | Extension (open) |
| Agent identifier | Only for an agent that serves several principals; never for an agent that serves one person | Requirement 4; 5.5 | Extension (open) |
| Operator also vetted the principal | Where a platform is the operator and also the certification authority that vetted the principal | 5.5 | Extension (open) |
| Status | Where the badge's status is published | 5.4.7 | Extension (open) |

The class is the operator's declaration, and the face is the face of the enrollment the badge was minted under; where the trader face was enrolled on the person's own declaration, the face counts as that declaration (requirement 1). A relying party may use a declaration to refuse, never as a reason to trust more (3.4; Appendix E.4). A badge whose principal differs from the one the minting certificate names fails (5.4.3; Appendix E.4).

## 4. Certificates for keys

Every certificate in this section is logged whole, as on the web (5.4.6).

**An organization's anchor key.** Issued by the certification authority after the key signs its own certificate request (5.5, step 5). It names the organization's identifier set (Section 6.2). An organization has one current anchor key across all certification authorities (requirement 6). A key that a change replaced reads "superseded"; one declared compromised reads "keyCompromise" (5.4.7; RFC 5280, section 5.3.1).

**An organization's minting key.** Issued by the certification authority against a consent the organization signs with its anchor key naming that operator (5.4.3), and naming the one organization it may mint for.

**An operator's minting key and certifying key for persons.** One of each per operator, plus a certified spare (5.4.3; Appendix G.2). The certifying key's certificate states, as its certificate policy (RFC 5280, section 4.2.1.4), that the key may certify only persons the authority enrolled with that operator, and only with the fields of a site certificate (Appendix G.5, step 3).

**A person's site certificate.** Issued by the operator's certifying key at the person's first deal at a site (Appendix G.5). It states:

- "verified adult";
- the assurance level and the verification route;
- the nickname for that site and the site's origin;
- in place of the person, a sealed code of the enrollment number (Section 11).

It carries no name. Each face of a person has its own enrollment, so its own site certificates (5.6).

## 5. The declaration

The declaration is an HTTP message signature (RFC 9421) made by the agent's signer with the badge key (requirement 9; 5.4.4).

- It signs over at least `@method` and `@target-uri`, with the signature parameters `created` and `nonce`. The nonce is random, and a verifier refuses one it has already accepted, or a `created` time outside the window it accepts (Appendix E.4, item 1).
- It signs no message content and adds no fact to what the badge says (3.4).
- The badge and its chain reach the verifier by the X.509 scheme of the Signature-Key header, or through a key directory to which the request points with its Signature-Agent header (5.4.4). Either way, the header or the directory only delivers the key; trust comes from the chain.
- A TLS client certificate may accompany the declaration but never replaces it (Table 10).

Carriers forward and only actors declare (requirement 9; Table 9). A carrier that builds its own request for the agent asks the agent's signer to sign the declaration for that exact request.

## 6. Statements in the folder

### 6.1 The envelope

Each statement is an SD-JWT verifiable credential. The files in `schemas/statements/` describe its claims after any selective disclosures are processed. Every statement carries:

- `iss`, `iat`, `exp` and, where used, `nbf`;
- `vct`, the statement's type, one per file;
- `status`, the entry in its issuer's token status list (Section 9);
- where it is a relay, `relay`: the register read and when, and for a relayed certificate of insurance, whom the relay was confirmed with (3.6; 5.5);
- where its issuer has a limit of liability, `liability_limit` (5.2).

A statement is bound to the principal by name, not by a key the agent holds (3.7; condition 2). This profile therefore requires no holder key binding. A statement that a verifier cannot read under this schema counts as absent, including one a platform adds of its own (5.5; Appendix E.3, item 3).

### 6.2 Whom a statement names

The `principal` claim takes one of three forms (`common.schema.json`, `PrincipalRef`):

- **An organization:** its identifier set: the registry identifier with its register's namespace, the legal name, the legal form as an ISO 20275 code, the registration date and, where it has one, the LEI. Each field states its tier: verified, not corroborated, or none (5.5).
- **A person acting privately:** the site and the sealed code in the person's site certificate for that site. Only that site can open it (3.7; Appendix G.5, step 6).
- **A person who trades:** the trader face's enrollment number. The operator gives the site the salt for its certificate, so the site can check that the site certificate's sealed code opens to that number (Appendix G.5, step 6).

Statements about the participant itself, such as what it runs or what a certifier certified, name the artifact, the deployment or the agent instead (requirement 5; condition 2).

### 6.3 The statement types

| Type (`vct` suffix) | Asserts | Signed by | First shown | Source |
|---|---|---|---|---|
| `governance-limits` | The limits the principal set (kinds of data, where data may go, actions never to take) and the governance system it named; the principal's own instructions, usable only to refuse | Certification authority, from the enrollment | Before negotiation | Requirement 2; Table 7 |
| `governance-link` | That a named governance system, by name and version, governs a named deployment, with the certifier's accreditation or designation | A certifier competent for the link | Before negotiation | Requirement 2; Appendix E.5 |
| `record-entry` | One published decision about the principal, adverse or neutral, marked reversed where it was reversed | The body that made the decision | Before negotiation | Requirement 3; 5.5 |
| `record-counts` | Deals formed and completed, distinct counterparties, the share of those registered under twelve months, the largest completed deal, over a named period, marked where the organization holds its own key and the counts are its own statement | Custodian of the anchor key | Before negotiation | Requirement 3; 5.5 |
| `change-of-control` | The date of the last change of control: a date labelled with its kind, or one of the fixed statements 5.3 lists | The register, a relay of it, or the certification authority for the substitute | Before negotiation | Requirement 3; 5.3 |
| `artifact` | The hash of the exact artifact the participant runs, with its configuration, and its producer | The producer | Before negotiation | Requirement 5 |
| `certification` | What a certifier certified: an artifact, a deployment, a certification within a class, data handling, or a role in shared work; with scheme, level and period | An accredited or designated certifier | Before negotiation; data handling, on request | Requirements 5, 12 and 14; 5.2 |
| `producer-assessment` | An assessment or designation of the producer | A public authority | Before negotiation | Requirement 5 |
| `tax-registration` | A tax registration, the authority entitled to the tax, and the classification | The tax authority, or a relay of its online check | Before negotiation or at commitment, on request | Requirement 8 |
| `agreement-kinds` | The kinds of agreement the agent may sign, from published lists, and the law of the consent | Certification authority, from the enrollment | Before negotiation, on request | Requirement 10 |
| `licence` | A licence or a clearance for an activity | The regulator or authority that granted it, or a relay of its register | Before negotiation, on request | Requirement 10 |
| `size-band` | The lowest of the five bands that contains the per-deal ceiling, in US dollars; never the ceiling | Certification authority, from the enrollment | Before negotiation | Requirement 11; Appendix E.9 |
| `bank-reference` | A bank's reference, given with the principal's consent; never money | The bank | Before negotiation, on request | Requirement 11 |
| `guarantee` | A guarantee naming the relying party, or tied to a negotiation | The issuing bank | Before negotiation, on request, when tied to the negotiation; at commitment | Requirement 11; 5.5 |
| `assurance` | Money reserved for the relying party, or a credit decision | The party that holds the money or takes the credit risk | At commitment | Requirement 11 |
| `bond` | A bonded floor: total, sharing, per-claim cap, claim window, trigger and the amount a relying party may rely on | The surety | At commitment | Requirement 11; 5.5 |
| `insurance-evidence` | Evidence of coverage: insurer, type, limit, whether shared, territory, period, whether the agent's own actions are covered or excluded, and any undertaking toward the relying party | The insurer, or a relay of its certificate | Before negotiation or at commitment, on request | Requirement 13; 5.5 |
| `workflow-participation` | Whether the agent works only alone, as a member, as a coordinator, or as a coordinator of coordinators | Certification authority, from the enrollment | Before negotiation | Requirement 14 |
| `dispute-forums` | The forums the principal accepts, with seat and governing law | Certification authority, from the enrollment | Before negotiation, on request | Requirement 15 |
| `scheme-membership` | Membership of a scheme that binds its members to a dispute body | The scheme | Before negotiation, on request | Requirement 15 |
| `person-legal-name` | A person's legal name. For a person acting privately, for one site and with the law that requires it; for a person who trades, with the identifier under which they trade | Certification authority, or a relay of another issuer | Where a law requires it; for a person who trades, before negotiation, on request | 3.8; Table 11; Appendix G.5; Appendix G.6 |
| `partnership` | A partnership without legal personality: trading name, register entry, partners who may sign | *(open)* Appendix G.8 does not name the signer | Before negotiation, on request | Appendix G.8 |

A verifier checks every statement under Appendix E.3 and E.5, and at commitment under E.7. What a person shows differs: a person's agent shows no kinds of agreement and no size band, and a person acting privately also shows no record, no licences, nothing financial and no dispute terms (3.8; requirements 3, 10, 11, 13 and 15). The schema files refuse a statement of those kinds that names a principal who never shows it.

Requirements 2 and 5 also let an attestation of the runtime show which governance system governs the agent, or that the participant runs the certified artifact. Such an attestation is evidence signed by the hardware, in the formats built for it (RFC 9334), and this schema does not define one.

The coded fields name the published list each value comes from (`CodeFromList`), because a value written in a party's own words cannot be checked by a stranger (requirement 10). `registries/registries.json` holds the starting values the paper fixes.

## 7. Acts: deals, refusals and consents

The anchor key signs only three kinds of act, and each signature names its act: a deal, a consent, and the key's own housekeeping, such as its certificate request (3.4).

**The fingerprint.** A deal's fingerprint is SHA-256 over the deal object in the JSON Canonicalization Scheme (Table 10). Both sides compute it from the same bytes. *(proposed)* Consents use the same fingerprint, for one rule across the anchor key's acts.

**The signature.** *(proposed)* Each signature is a JWS (RFC 7515) with a detached payload, the payload being the fingerprint. Its protected header carries the algorithm, the signer's certificate chain or a reference to it, and the parameter `upi_act` with the value `deal` or `consent`, listed in `crit`. A verifier that does not find the act it expects refuses the signature.

**A deal** (`schemas/acts/deal.schema.json`). The relying party sends the deal signed as its offer, and receives it signed by the principal's anchor key, or a refusal (3.8; 5.5). Both parties sign the same object; a further principal to a joint deal, a `joint_party`, signs the same object with its own anchor key (5.6, Table 11, Sharing). The commitment carries two RFC 3161 timestamps over the fingerprint, from listed services run by different operators, at least one obtained by the counterparty itself (5.4.6). The deal names the forum that applies, chosen from those both sides accept (requirement 15), and carries any certification that law makes authoritative when the principal gives it (requirement 8). A change, a completion or a cancellation is a later record that names the deal as formed by its fingerprint (3.4; requirement 3). This schema fixes no format for the terms themselves.

For a deal with a person, the site signs its offer together with the full text the person will see, with amounts and dates in fixed formats and without characters that reverse the direction of text (Appendix G.6, step 2). On the site's own route, the site shows a short code taken from the fingerprint, and the operator's approval prompt shows the same code (Appendix G.6, step 4). *(proposed)* The short code is the first eight characters of the RFC 4648 base32 encoding of the fingerprint.

**A refusal** (`refusal.schema.json`). It names the offer by its fingerprint and gives no reason (3.8).

**A consent** (`consent.schema.json`). Authority given to a named party, signed with the anchor key of the principal that gives it. Three kinds are defined: a hand-off of work under requirement 14, a mandate (requirement 1; Appendix G.8), and an organization's consent naming its operator (5.4.3). A hand-off names the receiving agent, the task, which of the principal's data the agent may use, with whom it may share them, the expiry and a number used once (requirement 14). *(proposed)* The task, the data and the sharing are each a list, and a consent passed on names a subset of each list in the consent before it, so that a verifier can check that it only narrows (Appendix E.8). A mandate names its audience, its scope as the list of tasks, its expiry and a number used once (Appendix G.8); an organization's consent naming its operator ends when the minting certificate is revoked (5.4.3). The custodian that signed it publishes its status (5.4.7). A withdrawal is a later record of the consent, signed with the principal's current anchor key. Consents are not logged (5.4.6).

**A chain of consents** (`consent-chain.schema.json`). The consents behind delegated work, in order, the first given by the original principal. A verifier checks the chain under Appendix E.8. A chain carries no authority to commit. How the chain travels with each request on the delegated work is left to the governance layer.

## 8. The provenance record

Each output offered for reliance carries a provenance record (requirement 7; `schemas/provenance/provenance-record.schema.json`). It holds:

- the output's hash;
- a commitment to the record of the conditions under which the output was produced, which reveals nothing about them and cannot link two outputs produced under the same conditions;
- a trusted time of signing, from an RFC 3161 timestamp or a transparency log's record of inclusion;
- its audience and its validity period, mandatory for an output offered for reliance;
- for an output derived from other outputs, their hashes;
- for high-rate outputs signed as a batch, the proof that this output is included in the batch *(proposed: the layout of that proof)*.

It is signed by the governance system that governs the participant; for a person, the operator's governance system signs, so the record never identifies the person (requirement 7; Table 11). The signer must be recognizable to the relying party. For a sensor or data source that no governance system governs, the source's own signature, with a key its certification under requirement 5 names, meets requirement 7 (Appendix A). A verifier checks the record under Appendix E.8.

Requirement 7 names who signs the record. The record's encoding, and how it is carried with an output, are left to the governance layer.

## 9. Status

- Each issuer publishes the status of what it issued as a token status list that verifiers download, with a certificate revocation list as the fallback where that format is used. Each item names where its status is published. Each list states how long a verifier may keep it (5.4.7).
- Each of a person's site certificates, and each statement issued about a person for one site, has its own entry at a position chosen at random. Operators republish their lists at fixed intervals (5.4.7; Appendix G.5).
- The operator can suspend an agent's badges at once, without touching the enrollment or any statement (5.4.7).
- Organizations' status changes are also pushed to relying parties that subscribe, with the OpenID Shared Signals Framework and CAEP. The enrolling authority's notices of new log entries that name an organization travel on the same channel (5.4.6). A person's status changes are never pushed (requirement 6).

## 10. The log

What is logged (5.4.6):

- the certificates for anchor keys, including each of a person's site certificates;
- the certificates for operators' minting keys and, for persons, their certifying keys;
- the statements in the folder;
- changes of anchor key;
- each time a person's nickname is traced back to the person.

Badges, deals and consents are not logged.

A certificate is logged whole. For every other item, an entry (`schemas/log/log-entry.schema.json`) shows who issued it, its kind, whom it names and when it was issued, with the hash of the signed statement; never what the statement says. An entry about an organization names its registry identifier and, where it has one, its LEI. An entry about a person names a sealed code with its own fresh salt, so the log cannot link two entries about the same person. A change of an organization's anchor key carries its effective time, at least seven days after the entry unless the organization's vetted contact confirms the change sooner. A person's change of operator is one entry for all the person's site keys, effective seven days after it is entered, or at once where the former operator has failed or will not cooperate (5.4.7; Appendix G.7). A tracing entry shows only that a nickname was traced, by whom and when. Each party that can trace persons signs and logs yearly totals (`tracing-totals.schema.json`). Where a register's number is found to name a different organization, the authority logs that the number was reassigned (5.5).

Each entry goes into two logs run by different operators, or into one log whose checkpoints a quorum of listed witnesses cosign. At commitment, a relying party needs proof that the entry was included, and by default refuses an item it relies on without that proof (5.4.6; Appendix E.3, item 7) *(default)*.

## 11. Nicknames and sealed codes

**The sealed code** (5.4.6). A hash of the person's enrollment number together with a fresh 512-bit salt, with SHA-256. *(proposed)* `sealed_code = SHA-256(salt || UTF-8(enrollment_number))`, where `salt` is 64 random bytes, written in base64url. Whoever holds the salt can show that an entry concerns a given enrollment number; destroying the salt closes it for good. The person's operator draws and keeps the salt for every entry about its persons (5.4.6).

**The nickname** (Appendix G.4). A keyed hash (HMAC) of the site's web origin under the person's nickname key, with SHA-256, truncated to 128 bits and written as text. *(proposed)* `nickname = base32(first 16 bytes of HMAC-SHA-256(nickname_key, UTF-8(origin)))`, lowercase, without padding. After a reset of that site, the input is the origin together with the reset value: *(proposed)* `UTF-8(origin) || 0x00 || reset_value`.

## 12. Profile parameters

`registries/registries.json` lists the values the paper fixes for the shared core: the badge's validity, what the declaration signs over, the deal fingerprint, the two timestamps, the logging rule at commitment *(default)*, the salt and nickname lengths, the seven-day waits for a key change and a ceiling raise, and that a person's status changes are never pushed.

The maximum age of each kind of relayed fact is a published default: one day *(default)* for facts that can change on any day, such as a licence or registration in force, good standing or insurance in force; one year *(default)* for facts that rarely change, such as a registration date, legal form or registered name (Appendix E.3, item 6). A sector that publishes its own profile sets values of its own under the rules and regulations that apply to it.

## 13. What this draft does not yet fix

- *(open)* The object identifier arc for the badge's extensions, and an ASN.1 module for them.
- *(open)* The semantics identifier for a registry identifier carried in an X.509 certificate.
- *(open)* A binding of the statements to authentic chained data containers, which Table 10 admits.
- *(open)* The signer of the partnership statement (Section 6.3).
- *(proposed)* The byte layouts in Sections 7 and 11, the narrowing rule for consents in Section 7, and the layout of a batch's proof of inclusion in Section 8, open to comment.

How a statement is requested and presented, how a relying party learns which issuers are eligible, and what a relying-party profile requires are outside this schema (5.2; 3.10, condition 6).
