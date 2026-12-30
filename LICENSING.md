# Licensing and interoperability policy

Status: Accepted intent; specific licences and legal mechanisms pending.  
Date: 2026-12-29

This document is a policy and planning record, not a licence or grant of rights. Do not interpret proposed licence names as licences already applied to the repository. Before publishing implementation or hardware-design files, obtain maintainer approval of appropriate operative licence texts, notices and contribution terms.

## Intended boundaries

| Material | Intended treatment | Candidate (not yet adopted) |
|---|---|---|
| Core audio engine, device software and project-developed firmware | Free/open-source; protect shared improvements | GPL-3.0 (version details pending) |
| Official controller applications | Free/open-source | GPL-3.0 |
| SDKs and integration libraries | Permissive to facilitate proprietary and open implementations | Apache-2.0 |
| Protocol specifications and conformance requirements | Public and usable by independent implementations | CC BY 4.0, with any necessary additional rights addressed |
| General documentation | Open | CC BY-SA 4.0 |
| General-purpose development tooling and reusable hardware development tools | Open; preferably permissive | To be selected |
| Complete first-party product PCB and mechanical designs | Source-available, with personal-use/build/repair/modification rights; commercial reproduction requires separate permission | Non-commercial hardware terms to be selected |
| Project branding and compatibility marks | Separately governed | Trademark and compatibility policy to be developed |

Third-party components retain their own applicable terms. Check dependency compatibility, redistribution permissions and any patents or other rights before adoption.

## Reference hardware

Intended permissions include inspecting, downloading, building for personal use, repairing, and modifying first-party designs for personal use, and sharing non-commercial modifications under appropriate terms. Commercial manufacture and sale of copies or commercial derivatives of protected complete first-party product designs should require separate permission or a commercial licence.

Independent designs that implement the open standard, including competing proprietary devices, are expressly welcome. The hardware policy is not intended to restrict commercial use of open software under its own licence, independent product engineering, or mixing first-party and third-party products.

Non-commercial restrictions mean these complete reference product designs are source-available rather than open-source hardware in the conventional sense. The scope of protected designs, treatment of reusable subassemblies, repair and resale, commercial derivatives, enforceability for physical products, and contributor rights all require explicit review. Do not invent a custom licence or publish protected design sources before that review.

## Compatibility

The standard should be independently implementable. Shared standardized capabilities must interoperate regardless of manufacturer; optional proprietary extensions must not undermine that interoperability. A product is not required to implement every optional capability.

The intended approach combines open-source licensing for shared implementation code, independent open protocol specifications, and an accessible conformance suite plus compatibility-mark policy. Software licensing alone cannot guarantee interoperability or stop independently developed competing closed ecosystems; compatibility claims and any official mark must have separately defined criteria. No certification process or trademark is established yet.

## Release checklist (to be formalized)

- Approve actual per-component licences and contribution terms.
- Document licensing boundaries and dependency compatibility.
- Review protocol implementation rights and applicable third-party intellectual property.
- Approve hardware design rights and commercial licensing terms with qualified legal review.
- Define accessible compatibility profiles, test procedures and mark rules.
- Apply explicit licence notices before releasing relevant code or design files.
