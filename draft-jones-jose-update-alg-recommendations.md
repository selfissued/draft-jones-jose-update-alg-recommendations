---
title: "Updating JOSE and COSE Algorithm Recommendations"
abbrev: "Updating JOSE & COSE Alg Recommendations"
category: std
updates: 7518, 7519, 8037, 8812, 9053, 9864

docname: draft-jones-jose-update-alg-recommendations-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "Javascript Object Signing and Encryption"
keyword:
 - Cryptography
 - Cryptographic Agility
 - Post-Quantum
 - Deprecate
venue:
  group: "Javascript Object Signing and Encryption"
  type: "Working Group"
  mail: "jose@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/jose/"
  github: "selfissued/draft-jones-jose-update-alg-recommendations"
  latest: "https://selfissued.github.io/draft-jones-jose-update-alg-recommendations/draft-jones-jose-update-alg-recommendations.html"

author:
 -
    fullname: Michael B. Jones
    organization: Self-Issued Consulting
    email: michael_b_jones@hotmail.com
    uri: https://self-issued.info/
    country: United States
 -
    fullname: John Bradley
    organization: Yubico
    email: ve7jtb@ve7jtb.com
    country: Canada
 -
    fullname: Orie Steele
    organization: Tradeverifyd
    email: orie@or13.io
    country: United States

normative:
  RFC7518:
  RFC7519:
  RFC8032:
  RFC8037:
  RFC8812:
  RFC9053:
  RFC9864:

informative:
  RFC9964:
  I-D.ietf-jose-pq-composite-sigs:
  I-D.ietf-jose-hpke-pq-pqt:
  I-D.ietf-cose-hpke:
  I-D.ietf-hpke-hpke:

  IANA.JOSE:
     author:
        org: IANA
     title: JSON Object Signing and Encryption (JOSE)
     target: https://www.iana.org/assignments/jose

  IANA.COSE:
     author:
        org: IANA
     title: CBOR Object Signing and Encryption (COSE)
     target: https://www.iana.org/assignments/cose

  NIST.PQC:
     author:
        org: National Institute of Standards, Computer Security Research Center
     title: Post-Quantum Cryptography
     target: https://csrc.nist.gov/projects/post-quantum-cryptography
     date: December 04, 2026

  NSA.CNSA.2015:
     author:
        org: National Security Agency | Central Security Service
     title: Commercial National Security Algorithm Suite
     target: https://web.archive.org/web/20220218193742/https://apps.nsa.gov/iaarchive/programs/iad-initiatives/cnsa-suite.cfm
     date: August 2015

  NSA.CNSA.2.0:
     author:
        org: National Security Agency/Central Security Service
     title: Commercial National Security Algorithm Suite 2.0
     target: https://www.nsa.gov/Resources/CNSA-Suite/
     date: May 2025

  NSA.Immediate.PQ:
     author:
        org: National Security Agency/Central Security Service
     title: NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems
     target: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
     date: December 2, 2026

  NSA.PQ.Actions:
     author:
        org: National Security Agency | Cybersecurity Advisory
     title: Immediate Actions to Push Toward Post-Quantum
     target: https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF
     date: December 2026

  Anthropic.OpenAI.Advances:
     author:
        org: Anthropic and OpenAI
     title: Joint statement from Anthropic and OpenAI on recent advances in cryptography
     target: https://www.anthropic.com/news/joint-statement-cryptography
     date: December 5, 2026

  Chrome.P-256:
     author:
        org: Google
     title: Keeping HTTPS Connections Safe in Chrome
     target: https://blog.google/security/keeping-https-connections-safe-in-chrome/
     date: December 3, 2026

  ISO.18013-5:
     author:
        org: ISO/IEC JTC 1/SC 17 Cards and security devices for personal identification
     title: "ISO/IEC 18013-5:2021 Personal identification — ISO-compliant driving license — Part 5: Mobile driving license (mDL) application"
     target: https://www.iso.org/standard/69084.html
     date: 2021


...

--- abstract

Advances in cryptography are continually revealing weaknesses
in widely-used cryptographic algorithms.
This specification deprecates specific algorithms and elliptic curves registered for use with
JSON Object Signing and Encryption (JOSE) and
CBOR Object Signing and Encryption (COSE)
that have been determined to have been weakened since their initial registrations.
It also updates key size requirements for specific algorithms.

This specification updates RFCs 7518, 7519, 8037, 8812, 9053, and 9864
by deprecating algorithms and elliptic curves defined and used by them
that are no longer recommended for use
according to current guidance by government and industry bodies.

--- middle

# Introduction {#intro}

"The Times They Are A-Changin'" - Bob Dylan's anthem from 1964 -
is an apt description of the current cryptographic landscape.
The push towards the use of post-quantum cryptography {{NIST.PQC}} {{NSA.CNSA.2.0}}
is accelerating.
Both government {{NSA.Immediate.PQ}} {{NSA.PQ.Actions}}
and industry {{Anthropic.OpenAI.Advances}} {{Chrome.P-256}}
bodies are weighing in.
At the same time, long-standing cryptographic guidance {{NSA.CNSA.2015}}
has also not always been applied.

This specification deprecates specific
JSON Object Signing and Encryption (JOSE) and
CBOR Object Signing and Encryption (COSE)
algorithms and elliptic curves
that have been determined to have been weakened since their initial registrations
or are no longer considered fit for purpose by pertinent authorities.

This specification is about what to no longer do.
Making recommendations about what to do instead,
such as recommending the use of particular post-quantum algorithms {{RFC9964}}
for specific purposes is out of scope.

# Conventions and Definitions

{::boilerplate bcp14-tagged}


# Deprecated Algorithms {#algs}

This section deprecates specific algorithms for use with JOSE and COSE.
All of these changes are informed by the guidance in
{{NSA.CNSA.2015}} and {{NSA.PQ.Actions}}.

The algorithm registrations in the tables below are to be marked as "Deprecated".
In the tables,
"JOSE" refers to the IANA "JSON Web Signature and Encryption Algorithms" registry and
"COSE" refers to the IANA "COSE Algorithms" registry.

## ECDSA with P-256

| Registry | Algorithm Name | Algorithm Description | Reference |
|----------|----------------|-----------------------|-----------|
| JOSE | ES256 | ECDSA using P-256 and SHA-256 | {{RFC7518}} |
| COSE | ESP256 | ECDSA using P-256 curve and SHA-256 | {{RFC9864}} |

### Removing RFC 7519 Recommendation for ES256

This statement is removed from {{Section 8 of RFC7519}} (Implementation Requirements):

{:quote}
> It is RECOMMENDED that implementations also support ...
> ECDSA using the P-256 curve and the SHA-256 hash algorithm ("ES256").

Note that the recommendation to support RSASSA-PKCS1-v1_5 with the SHA-256 hash algorithm ("RS256")
that occurs in the same sentence is not removed.

## ECDSA with secp256k1

| Registry | Algorithm Name | Algorithm Description | Reference |
|----------|----------------|-----------------------|-----------|
| JOSE | ES256K | ECDSA using secp256k1 curve and SHA-256 | {{RFC8812}} |
| COSE | ES256K | ECDSA using secp256k1 curve and SHA-256 | {{RFC8812}} |

## EdDSA with Ed25519

| Registry | Algorithm Name | Algorithm Description | Reference |
|----------|----------------|-----------------------|-----------|
| JOSE | Ed25519 | EdDSA using the Ed25519 parameter set in Section 5.1 of {{RFC8032}} | {{RFC9864}} |
| COSE | Ed25519 | EdDSA using the Ed25519 parameter set in Section 5.1 of {{RFC8032}} | {{RFC9864}} |

## ECDSA with BrainpoolP256r1 and BrainpoolP320r1

| Registry | Algorithm Name | Algorithm Description | Reference |
|----------|----------------|-----------------------|-----------|
| COSE | ESB256 | ECDSA using BrainpoolP256r1 curve and SHA-256 | {{RFC9864}} |
| COSE | ESB320 | ECDSA using BrainpoolP320r1 curve and SHA-384 | {{RFC9864}} |


# Deprecated Elliptic Curves {#curves}

This section deprecates specific elliptic curves for use with COSE and JOSE.
All of these changes are informed by the guidance in
{{NSA.CNSA.2015}} and {{NSA.PQ.Actions}}.

The elliptic curve registrations in the tables below are to be marked as "Deprecated".
In the tables,
"JOSE" refers to the IANA "JSON Web Key Elliptic Curve" registry and
"COSE" refers to the IANA "COSE Elliptic Curves" registry.

## P-256 Curve

| Registry | Curve Name | Curve Description | Reference |
|----------|------------|-------------------|-----------|
| JOSE | P-256 | P-256 Curve | {{RFC7518}} |
| COSE | P-256 | NIST P-256 also known as secp256r1 | {{RFC9053}} |

## secp256k1 Curve

| Registry | Curve Name | Curve Description | Reference |
|----------|------------|-------------------|-----------|
| JOSE | secp256k1 | SECG secp256k1 curve | {{RFC8812}} |
| COSE | secp256k1 | SECG secp256k1 curve | {{RFC8812}} |

## Ed25519 Curve

| Registry | Curve Name | Curve Description | Reference |
|----------|------------|-------------------|-----------|
| JOSE | Ed25519 | Ed25519 signature algorithm key pairs | {{RFC8037}} |
| COSE | Ed25519 | Ed25519 for use w/ EdDSA only | {{RFC9053}} |

## X25519 Curve

| Registry | Curve Name | Curve Description | Reference |
|----------|------------|-------------------|-----------|
| JOSE | X25519 | X25519 function key pairs | {{RFC8037}} |
| COSE | X25519 | X25519 for use w/ ECDH only | {{RFC9053}} |

## BrainpoolP256r1 and BrainpoolP320r1 Curves

| Registry | Curve Name | Curve Description | Reference |
|----------|------------|-------------------|-----------|
| COSE | brainpoolp256r1 | BrainpoolP256r1 | {{ISO.18013-5}} |
| COSE | brainpoolp320r1 | BrainpoolP320r1 | {{ISO.18013-5}} |

Note that the change controller for these Brainpool curve registrations is
ISO/IEC JTC 1/SC 17/WG 10,
therefore coordination to make these changes would be required.

# ECDH and Deprecated Elliptic Curves {#ecdh}

Elliptic Curve Diffie-Hellman (ECDH) key agreement utilizes elliptic curves.
{{RFC7518}} and {{RFC9053}} define how to perform
ECDH key agreement using the P-256 curve.
{{RFC8037}} and {{RFC9053}} define how to perform
ECDH key agreement using the X25519 curve.
Performing ECDH with either of these now deprecated curves is likewise deprecated.


# Notes on Other Uses of the Algorithms

Some of the deprecated algorithms are also used as components of
composite algorithms,
such as those defined by {{I-D.ietf-jose-pq-composite-sigs}},
and HPKE {{I-D.ietf-hpke-hpke}} algorithms,
such as those defined by {{I-D.ietf-jose-hpke-pq-pqt}} and {{I-D.ietf-cose-hpke}}.
It is a working group decision whether to remove such uses
from working group drafts before their completion.
This specification does not attempt to do so.


# Security Considerations {#security}

All of the deprecations and changes made by this specification
are motivated by the security considerations and requirements described by
the documents providing rationale informing the deprecations and changes.

## Threats and Urgencies

Some of the threats facing these algorithms, ranked by urgency, are:

1. Future attack improvements can expose encrypted traffic recorded today
   ("store now, decrypt later"),
   therefore key agreement (ECDH) is the most urgent.

2. Long-lived signing keys (e.g., CA, trust anchor, or issuer keys) come next.
   In line with this, Chrome is planning to distrust P-256 CA keys in March, 2027
   {{Chrome.P-256}}.

3. Keys bound to a device or a single presentation
   (e.g., SD-JWT key binding, mdoc device authentication)
   must be attacked one key at a time and within their lifetime,
   and so are less urgent unless specific threats to particular uses are anticipated.


# IANA Considerations {#iana}

The JOSE Implementation Requirements fields in the {{IANA.JOSE}} registries
"JSON Web Signature and Encryption Algorithms" and
"JSON Web Key Elliptic Curve"
for the algorithms in {{algs}} and the elliptic curves in {{curves}}
are updated to "Deprecated".

The Recommended fields in the {{IANA.COSE}} registries
"COSE Algorithms" and "COSE Elliptic Curves"
for the algorithms in {{algs}} and the elliptic curves in {{curves}}
are updated to "Deprecated".

Also, please add this RFC (once approved) to each changed row's Reference field
so readers can trace the new status.

--- back

# Acknowledgments
{:numbered="false"}

The authors wish to thank
Andrea Moro
and
Alessandro Tomasi
for their contributions to the specification.

This work was supported by Fondazione Bruno Kessler (FBK).


# Document History
{: numbered="false"}

-01

* Corrected unintentional removal of recommendation for RS256 from JWT.
* Corrected "store now, decrypt later".
* Deprecate use of BrainpoolP256r1 and BrainpoolP320r1.
* Added notes on composite and HPKE uses of the algorithms.

-00

* Initial individual draft.
