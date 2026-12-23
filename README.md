# Identity schema for Universal Participant Identity

**Current version:** [version 0.2](v0.2/SPEC.md), draft, December 2026, open to comment.

This repository holds the identity schema for version 2 of the paper *Universal Participant Identity for the Autonomous Economy* by Victor Davidenko: [doi.org/10.5281/zenodo.22867376](https://doi.org/10.5281/zenodo.22867376), an address that opens the newest version.

The paper states fifteen requirements for the facts a relying party needs about a participant it has never dealt with. It describes how independent authorities sign those facts, how an agent declares itself on every request, and how a relying party checks a full set of statements together. The schema fixes the meaning of each field the paper uses: what it asserts, who may sign it, and where the paper says how a verifier checks it.

> **Version 0.1 is superseded.** Version 0.2 replaces version 0.1 of the schema, released in September 2026. Version 0.1 stays available in [superseded/v0.1](superseded/v0.1/) under CC BY 4.0. The patent promise in Section 8 of the paper does not apply to version 0.1.

## What changed

Version 0.1 carried every fact as a field in its certificates and listed nine classes of participant. Version 0.2 separates two things. The badge travels with every request and carries only what a site needs at the door. The folder holds every other fact as a separate statement, signed by the authority competent for it. The classes of participant are now those of requirement 1.

## How to read it

Start with [v0.2/SPEC.md](v0.2/SPEC.md). It lists every artifact, the encoding every verifier reads, the fields of the badge and of each statement, the acts the anchor key signs, the provenance record, status, the log, and the constructions for nicknames and sealed codes. Each field points to the section of the paper that fixes its meaning. Where this schema and the paper differ, the paper applies.

The procedure a relying party runs to check statements together is specified in Appendix E of the paper, and an implementation is tested against that appendix. The person profile's added steps are in Appendix G.

Three marks appear in the text:

- **(default)** is a value that a country or a sector may replace by publishing its own profile;
- **(proposed)** is a byte layout or an encoding this draft proposes, open to comment;
- **(open)** is something this draft does not yet fix.

## Layout

```
v0.2/SPEC.md                         the specification of the fields and encodings
v0.2/schemas/common.schema.json      definitions every other file uses
v0.2/schemas/statements/             the statements in the folder, one file per type
v0.2/schemas/acts/                   deals, refusals, consents and chains of consents
v0.2/schemas/provenance/             an output's provenance record
v0.2/schemas/log/                    log entries and tracing totals
v0.2/registries/registries.json      starting values for coded fields, and the profile's parameters
v0.2/LICENSE, v0.2/NOTICE            Apache License 2.0
superseded/v0.1/                     version 0.1, superseded, CC BY 4.0
```

The JSON Schema files use draft 2020-12.

## Responses

Comments, corrections and answers to the open questions in Section 7.5 of the paper are welcome as issues in this repository. See [CONTRIBUTING.md](CONTRIBUTING.md). By posting an issue or a comment here, you license it under the Apache License 2.0.

## Licence and patents

The files in `v0.2` are published under the [Apache License 2.0](v0.2/LICENSE), with the notice in [v0.2/NOTICE](v0.2/NOTICE). Section 3 of that licence carries a patent licence for those files. The paper is published under CC BY 4.0, and its Section 8 states a separate patent promise for anyone who implements its requirements. No other patent rights are given here.

The author founded Scarp Protocol Inc., which develops governance software. The author has pending patent applications.

## Author

Victor Davidenko, [Scarp Protocol Inc.](https://scarpprotocol.com)
