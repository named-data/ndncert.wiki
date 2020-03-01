# NDN Certificate Management (NDNCERT) Protocol v0.3

>**Note**: NDNCERT protocol v0.3 is for future use and has not been implemented nor deployed.
It may subject to future changes after peer reviews.

## Changes

---

### Major Changes

* Remove DOWNLOAD phase
* Remove `_` from `_PROBE`, `_NEW`, `_CHALLENGE`
* Separate INFO out of PROBE phase
* Add Redirection extension to PROBE phase to improve scalability and usability
* PROBE phase become purely informational and there is no more bindings between PROBE and later phases
* CA can allow its users to get multiple certificates under the same identity name for different keys
* CA can allow its users to get certificates of a longer name (sub namespace) than the designated identity name

### Minor Changes

* Use TLV to replace JSON text used in PROBE, NEW, and CHALLENGE phases
* Use uncompressed ECHD public key in NEW phase

## Terminologies

---

* Issuer or Certificate Authority (CA). Issuer and CA are used interchangeably in this document. An issuer or a CA is the party who owns a namespace and can issue certificates to requesters who want to get a sub namespace from the issuer/CA.
* Requester or Client. Requester and client are used interchangeably in this document. A requester or a client is the party who wants to get a sub namespace and its corresponding certificate from an Issuer.
* `<variable>` represents one or more name components in NDN name. For example, `/<ca-prefix>/CA/INFO` refers to `/ndn/edu/ucla/CA/INFO` when CA's name is `/ndn/edu/ucla`


## 1. Overview

---

In Named Data Networking (NDN), to generate Data packets with legitimate names and verifiable signatures, an application (producer) needs to obtain a name and an associated certificate for that name.
The certificate application can either be accomplished manually or through automated means.
NDN certificate management protocol (NDNCERT) aims to enable automatic certificate management in NDN, including

* certificate application,
* certificate renewal
* certificate revocation

All aforementioned management operations will require certain out-of-band or in-band identity verification means.

Furthermore, NDNCERT allows a namespace owner to easily manage its sub-namespaces and corresponding certificates by

* becoming a certificate issuer for the parent namespace

or

* applying for certificates for valid sub namespaces from the same issuer as the one who issued the parent namespace to that entity.

For example, with NDNCERT, Alice (as a requester) can get a namespace `/ndn/edu/ucla/alice` from the issuer `/ndn/edu/ucla` after she successfully proves her identity.
After that, by utilizing NDNCERT protocol, Alice can become an issuer for namespace `/ndn/edu/ucla/alice` and issue names/certificates to her devices, e.g., designating name `/ndn/edu/ucla/alice/working-laptop` to her laptop.
If issuer `/ndn/edu/ucla` allows, Alice can also directly apply for namespace `/ndn/edu/ucla/alice/working-laptop` for her laptop directly from `/ndn/edu/ucla`.

>Note that NDNCERT does not impose any specific trust model or trust anchors.

## 2. Packet Specification

---

### 2.1 INFO phase

#### 2.1.1 Introduction

INFO phase is for a requester to download the profile of a CA.
A profile file contains this CA's requirement on name assignment, supported challenges, CA's certificate, etc.

The profile is needed for all the requesters who want to get/renew/revoke certificates from the CA.

#### 2.1.2 Packet Format

Interest format:

```
Name: /<CA-Prefix>/CA/INFO
Signature: Not required
Must Be Fresh: Not required
```

Data format:

```
Name: /<CA-Prefix>/CA/INFO
Content: JSON text of CA's profile
Signature: Signed by CA's identity key
```

#### 2.1.3 CA Profile

The syntax of CA profile is following JSON syntax.
The attributes in a CA profile contains:

* `ca-prefix`, string, the NDN name of the CA. This name should be reachable to requesters.
* `ca-info`, string, a brief introduction of the CA.
* `probe`, string in format of `attribute_1:attribute_2:...:attribute_n`, a list of attributes required by the CA to identify the name for a requester in the PROBE phase.
* `certificate`, string, base64 format of the CA's certificate
* (optional) `probe-encryption-key`, string, DER encoded RSA public key. This key is used to encrypt values of attributes in the PROBE phase.

> @TODO Zhiyi: need discussion. I added the probe-encryption-key to improve privacy because probe info may contain email, UUID, etc., potentially raising privacy issues.

An example

```
{
"ca-prefix": "/ndn/CA",
"ca-info": "NDN Testbed CA",
"probe": "email",
"certificate":  "Bv0CJAcsCANuZG4IBXNpdGUxCANLRVkICBG8IvRjFf8XCARzZWxmCAn9AAABWcgU2aUUCRgBAhkEADbugBX9AU8wggFLMIIBAwYHKoZIzj0CATCB9wIBATAsBgcqhkjOPQEBAiEA/////wAAAAEAAAAAAAAAAAAAAAD///////////////8wWwQg/////wAAAAEAAAAAAAAAAAAAAAD///////////////wEIFrGNdiqOpPns+u9VXaYhrxlHQawzFOw9jvOPD4n0mBLAxUAxJ02CIbnBJNqZnjhE50mt4GffpAEQQRrF9Hy4SxCR/i85uVjpEDydwN9gS3rM6D0oTlF2JjClk/jQuL+Gn+bjufrSnwPnhYrzjNXazFezsu2QGg3v1H1AiEA/////wAAAAD//////////7zm+q2nF56E87nKwvxjJVECAQEDQgAES9Cb9iANUNYmwt5bjwNW1mZgjzIkDJb6FTCdiYWnkMMIVxh2YDllphoWDEAPS6kqJczzCuhnGYpZCp9tTaYKGxZMGwEDHB0HGwgDbmRuCAVzaXRlMQgDS0VZCAgRvCL0YxX/F/0A/Sb9AP4PMTk3MDAxMDFUMDAwMDAw/QD/DzIwMzcwMTE3VDIxMjg0NhdIMEYCIQDXkR1hF3GiP7yLXq+0JBJfi9QC+hhAu/1Bykx+MWz6RAIhANwelBTxxZr2C5bD15mjfhWudK4I1tOb4b/9xWCHyM7F"
}
```

### 2.2 PROBE phase

#### 2.2.1 Introduction

tbd

#### 2.2.2 Packet Format

tbd

### 2.3 NEW phase

#### 2.3.1 Introduction

tbd

#### 2.3.2 Packet Format

tbd

### 2.4 RENEW phase

#### 2.4.1 Introduction

tbd

#### 2.4.2 Packet Format

tbd

### 2.5 CHALLENGE phase

#### 2.5.1 Introduction

tbd

#### 2.5.2 Packet Format

tbd

## 3. Issuance Protocol Specification

---

tbd

## 4. Renewal Protocol Specification

---

tbd

## 5. Revocation Protocol Specification

---

tbd
