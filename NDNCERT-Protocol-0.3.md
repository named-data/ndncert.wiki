# NDN Certificate Management (NDNCERT) Protocol v0.3

Authors

* Zhiyi Zhang (zhiyi@cs.ucla.edu)

Acknowledgement

* Junxiao Shi (https://yoursunny.com/m/)
* Davide Pesavento (davide.pesavento@nist.gov)
* Members from [NDN Dev Call](https://named-data.net/codebase/platform/support/mailing-lists/)

Note

* NDNCERT protocol v0.3 is for future use and has not been implemented nor deployed.
It may subject to future changes after peer reviews.

Ongoing Issues

* [x] Zhiyi: I added `max-validity-period` in CA profile because a requester require the information to determine the validity period.
* [ ] Junxiao: TLV evolvability guidelines should be followed by default, unless there's a reason to opt out of TLV evolvability guidelines.
* [x] Junxiao: Use version + segment in `/<ca-prefix>/CA/INFO` instead of timestamp
* [x] Junxiao and Davide: Add error response.
* [ ] Junxiao: Use [ABNF](https://tools.ietf.org/html/rfc5234) format for TLV packet format spec
* [ ] Junxiao: Consider merging "probe-parameter" and "challenge-parameter" into a single "parameter-key" TLV-TYPE, and merging "probe-parameter-value" and "challenge-parameter-value" into a single "parameter-value"  TLV-TYPE
* [ ] 

## Changes

### Major Changes

* Remove DOWNLOAD step
* Remove `_` from `_PROBE`, `_NEW`, `_CHALLENGE`
* Separate INFO out of PROBE step
* Add Redirection extension to PROBE step to improve scalability and usability
* PROBE step become purely informational and there is no more bindings between PROBE and later steps
* CA can allow its requesters to get multiple certificates under the same identity name for different keys
* CA can allow its requesters to get certificates of a longer name (sub namespace) than the designated identity name
* Add error handling

### Minor Changes

* Use TLV to replace JSON text used in PROBE, NEW, and CHALLENGE steps
* Use uncompressed ECC (Elliptic Curve Cryptography) public key in the ECDH (Elliptic Curve Diffie-Hellman) in NEW step

## Terminology

* Issuer or Certificate Authority (CA). Issuer and CA are used interchangeably in this document. An issuer or a CA is the party who owns a namespace and can issue certificates to requesters who want to get a sub namespace from the issuer/CA.
* Requester or Client. Requester and client are used interchangeably in this document. A requester or a client is the party who wants to get a sub namespace and its corresponding certificate from an Issuer.
* `<variable>` represents **one or more** name components in NDN name. For example, `/<ca-prefix>/CA/INFO` refers to `/ndn/edu/ucla/CA/INFO` when CA's name is `/ndn/edu/ucla`.
* `<timestamp>`, `<version>`, `<segment>`, and `<ParameterSha256Digest>` are **one** name component which contains a timestamp, a version ID, a segment ID, and a SHA256 digest value, respectively. Refer more details of these name components to [ndn name](https://named-data.net/publications/techreports/ndn-tr-22-2-ndn-memo-naming-conventions/).
* `<Request-ID>` is **one** name component containing a unique ID to identify the PROBE/application/renewal/revocation request.
* Parent namespace and sub namespace are used to refer to relations between the CA's name and a requested name. For example, we call `/example/alice` a child namespace with respect that `/example` is the parent namespace.
* Signed Interest or Interest Signature. All signed Interest packets appear in this document is supposed to follow the format as defined[signed Interest](http://named-data.net/doc/NDN-packet-spec/0.3/signed-interest.html).

> In implementation, before signed Interest packet format 0.3 is officially supported by NDN Testbed, the released version format of [signed Interest](http://named-data.net/doc/ndn-cxx/current/specs/signed-interest.html) will be used.

* TLV encoding. In this document, the TLV encoding of integer, string, and bytes all follow [NDN TLV encoding](http://named-data.net/doc/NDN-packet-spec/0.3/tlv.html).

## 1. Overview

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

### 2.1 INFO step

#### 2.1.1 Specification

INFO step is for a requester to download the profile of a CA.
A profile file contains this CA's requirement on name assignment, supported challenges, CA's certificate, etc.
The profile is needed for all the requesters who want to get/renew/revoke certificates from the CA.

Importantly, a requester should already have certain means to authenticate a CA's profile.
For example, the requester can be aware of the CA's public key in advance through out-of-band channels so that the requester can use the public key to verify the profile is truly generated by the expected CA.

Otherwise, the requester should not trust the profile.
However, by properly designing an identity verification challenge to be bidirectional (i.e., the CA verifies the requester's identity, while at the same time, the requester also verifies CA's identity), the requester can verify trust the CA in a later step.
For example, the challenge can be proof of awareness of a shared secret which is only known to the CA and the requester.

#### 2.1.2 Packet Format

Interest format:

| Field | Description |
|:-:|:-:|
| Name | `/<CA-Prefix>/CA/INFO` |
| Can Be Prefix | **True** |
| Must Be Fresh | Not required |
| Signature | Not required |

Data format:

| Field | Description |
|:-:|:-:|
| Name | `/<CA-Prefix>/CA/INFO/<version>/<segment>` |
| Content | TLV of CA's profile |
| Signature | Signed by CA's identity key |

A CA INFO Data packet is considered to be static and can be hosted by a repository.
By using version and segment components, the CA profile can be fetched with [NDN RDR protocol](https://redmine.named-data.net/projects/ndn-tlv/wiki/RDR).

#### 2.1.3 CA Profile

The attributes in a CA profile carried by INFO Data packet contains:

* `ca-prefix`, bytes value, the TLV of NDN name of the CA. This name should be reachable to requesters.
* `ca-info`, string value, a brief introduction of the CA.
* A number of `probe-parameter`, string value, a list of attributes required by the CA to identify the name for a requester in the PROBE step.
* `certificate`, bytes value, TLV of the CA's certificate.
* `max-validity-period`, non negative integer value, maximum allowed validity period of the desired certificate. The unit is second.

An example

```ASCII
T:Content, L, V:
  T:ca-prefix, L, V:"/ndn/CA"
  T:ca-info, L, V:"NDN Testbed CA"
  T:probe-parameter, L, V:"email",
  T:probe-parameter, L, V:"full name"
  T:max-validity-period, L, V:3600
  T:certificate, L, V:...
```

#### 2.1.4 TLV Type Number

| Attribute | TLV Type Number (decimal) |  TLV Type Number (hexadecimal) |
|:-:|:-:|:-:|
| ca-prefix | tbd | tbd |
| ca-info | tbd | tbd |
| probe-parameter | tbd | tbd |
| certificate | tbd | tbd |
| max-validity-period | tbd | tbd |

### 2.2 PROBE step

#### 2.2.1 Specification

PROBE is used by the requester to know which name is legitimate with respect to requester's identity information.
PROBE is useful when the CA needs to keep an association between a sub namespace with the identify of the owner of this sub namespace.

The PROBE step works as follows.

* Requester: prepare the parameters used for PROBE and send a PROBE Interest to the CA.
* CA: generate available names from the parameters input from the requester and replies them to the requester.

After PROBE, a requester can select one name among the names provided by the CA for his later certificate application.

If CA does not have any namespace available for the requester, CA should reply a Data packet containing the error message `No Available Names` as defined in Section 3.

#### 2.2.2 Packet Format

Interest format:
| Field | Description |
|:-----|---------------------:|
| Name | `/<CA-Prefix>/CA/PROBE/<ParameterSha256Digest>` |
| ApplicationParameters | A list of TLV tuples of `probe-attribute` and `probe-parameter-value` |
| Can Be Prefix | **False** |
| Must Be Fresh | **True** |
| Signature | Not required |

* `probe-parameter`, string value, the same as `probe-parameter` specified in the CA profile.
* `probe-parameter-value`, string value, the value of each `probe-parameter`.

Data format:
| Field | Description |
|:-----|---------------------:|
| Name | `/<CA-Prefix>/CA/PROBE/<ParameterSha256Digest>` |
| Content | A list of `Name` TLVs |
| Signature | Signed by CA's identity key |

* `Name`, bytes value, this is defined in [ndn packet format](http://named-data.net/doc/NDN-packet-spec/current/name.html).

An example.

```ASCII
Interest:
Name: /<CA-Prefix>/CA/PROBE/<ParameterDigest>
ApplicationParameters:
{
  T:probe-parameter, L, V:"email"
  T:probe-parameter-value, L, V:"zhiyi@cs.ucla.edu"
  T:probe-parameter, L, V:"full name"
  T:probe-parameter-value, L, V:"zhiyi zhang"
}

Data:
Name: /<CA-Prefix>/CA/PROBE/9A39DC3...
Content:
{
  T:Name, L, V:/ndn/edu/ucla/zhiyi@cs.ucla.edu
  T:Name, L, V:/ndn/edu/ucla/zhiyi
}
Signature
```

#### 2.2.3 PROBE Extension for Redirection

PROBE can be used for a root CA to redirect its requestors to sub CAs.
This extension helps to reduce the workload of the root CA and reduce the out-of-band configuration on requesters side, thus improving system scalability and usability.

In PROBE redirection extension, the Interest packet is the same as the one shown in 2.2.2.
However, the Data packet reply has a different content format.

Data format used in PROBE redirection extension:
| Field | Description |
|:-:|:-:|
| Name | `/<CA-Prefix>/CA/PROBE/<ParameterSha256Digest>` |
| Content | A list of TLV tuples of `ca-prefix` and `digest-of-cert` |
| Signature | Signed by CA's identity key |

To be more specific, the content carries following information.

* `ca-prefix`, bytes value, the name TLV of sub CA's prefix.
* `digest-of-cert`, bytes value, the SHA256 digest of sub CA's certificate.

NDNCERT protocol allows more than one sub CAs to be replied in the packet.
In this case, the requester can decide which sub CA to move on his/her certificate management operations.

#### 2.2.4 PROBE Extension for Privacy

When privacy of the parameters is a concern, ECDH can be used to generate an symmetric key to encrypt the parameters used in PROBE.
This requires an additional round trip before the normal PROBE round trip:

* Requester: generates a fresh ECC key pair for ECDH and send the PROBE Interest.
* CA: generate another fresh ECC key pair and reply the public key, salt, along with a request ID.

Both the requester and the CA will take self private key and received public key as input and execute ECDH along with HKDF to generate the symmetric key.
The symmetric key will be used to encrypt the Interest ApplicationParameters and Data Content used in the second round trip.

In the first round trip the Interest and Data are in the same format as defined in 2.2.3. but with different Interest ApplicationParameters and Data Content.

Interest format:
| Field | Description |
|:-:|:-:|
| Name | `/<CA-Prefix>/CA/PROBE/<ParameterSha256Digest>` |
| ApplicationParameters | `ecdh-pub` |
| Can Be Prefix | **False** |
| Must Be Fresh | **True** |
| Signature | Not required |

* `ecdh-pub`, bytes value, requester's ECC public key used for Elliptic-Curve Diffie-Hellman key agreement. The key should be encoded as its uncompressed format. Such a ECC public key should be generated with cryptographically secure pseudo random generator for every PROBE session. The ECC curve is prime256v1 (same as P-256 and secp256r1).

Data format:
| Field | Description |
|:-:|:-:|
| Name | `/<CA-Prefix>/CA/PROBE/<request-id>/<ParameterSha256Digest>` |
| Content | `ecdh-pub`, `salt`, `request-id` |
| Signature | Signed by CA's identity key |

* `ecdh-pub`, bytes value, the issuer's ECC public key used for Elliptic-Curve Diffie-Hellman key agreement. The key should be encoded as its raw format without compression. Such a ECC public key should be generated with cryptographically secure pseudo random generator for every NDNCERT session.
* `salt`, bytes value, 64 bits or longer random number. This value will be used in HKDF (HMAC based Key Derivation Function) to generate the symmetric AES-GCM-128 key to encrypt the Interest ApplicationParameters and Data Content used in CHALLENGE step.

In the second round trip, the Interest/Data are in the format of:

Interest format:
| Field | Description |
|:-----|---------------------:|
| Name | `/<CA-Prefix>/CA/PROBE/<request-id>/<ParameterSha256Digest>` |
| ApplicationParameters | `inital-vector`, `encrypted-payload` |
| Can Be Prefix | **False** |
| Must Be Fresh | **True** |
| Signature | Not required |

* `initial-vector`, 12 bytes value, the IV for AES GCM encryption.
* `encrypted-payload`, bytes value, the AES GCM ciphertext. The encrypted content contains the same TLVs as defined in 2.2.2
  * `probe-parameter`, string value, the same as `probe-parameter` specified in the CA profile.
  * `probe-parameter-value`, string value, the value of each `probe-parameter`.

Data format:
| Field | Description |
|:-:|:-:|
| Name | `/<CA-Prefix>/CA/PROBE/<request-id>/<ParameterSha256Digest>` |
| Content | `inital-vector`, `encrypted-payload` |
| Signature | Signed by CA's identity key |

* `initial-vector`, bytes value, the IV for AES GCM encryption.
* `encrypted-payload`, bytes value, the AES GCM ciphertext. The encrypted content contains the same TLVs as defined in 2.2.2 or 2.2.3
  * `Name`, bytes value, this is defined in [ndn packet format](http://named-data.net/doc/NDN-packet-spec/current/name.html).
  * `ca-prefix`, bytes value, the name TLV of sub CA's prefix.
  * `digest-of-cert`, bytes value, the SHA256 digest of sub CA's certificate.

#### 2.2.5 TLV Type Number

| Attribute | TLV Type Number (decimal) |  TLV Type Number (hexadecimal) |
|:-:|:-:|:-:|
| ca-prefix | tbd | tbd |
| digest-of-cert | tbd | tbd |
| probe-parameter | tbd | tbd |
| probe-parameter-value | tbd | tbd |
| initial-vector | tbd | tbd |
| encrypted-payload | tbd | tbd |

### 2.3 NEW step

#### 2.3.1 Specification

NEW is for requester to formally start a certificate application process.
The CA will also start to keep the request state.

The NEW step works as follows.

* Requester: prepare a pair of asymmetric key (e.g., RSASSA-PKCS1-v1_5, ECDSA), use the private key to sign the public key into a self-signed certificate, generate a fresh ECC key pair for ECDH, and send the NEW Interest
* CA: keep the request state, generate a fresh ECC key pair for ECDH, collect available challenges for identity verification, and send the NEW Data reply.

Both the requester and the CA will take self private key and received public key as input and execute ECDH along with HKDF to generate the symmetric key.
The symmetric key will be used to encrypt the Interest ApplicationParameters and Data Content used in the CHALLENGE.

After NEW, a requester can select one challenge among the challenges provided by the CA for his identity verification and enter the CHALLENGE step.

#### 2.3.2 Packet Format

Interest format:
| Field | Description |
|:-----|---------------------:|
| Name | `/<CA-prefix>/CA/NEW/<ParameterSha256Digest>` |
| ApplicationParameters | `ecdh-pub`,`cert-request` |
| Can Be Prefix | **False** |
| Must Be Fresh | **True** |
| Signature | Signed by the private key whose public key is going to be certified by the CA |

* `ecdh-pub`, bytes value, requester's ECC public key used for Elliptic-Curve Diffie-Hellman key agreement. The key should be encoded as its uncompressed format. Such a ECC public key should be generated with cryptographically secure pseudo random generator for every NEW-CHALLENGE session. The ECC curve is prime256v1 (same as P-256 and secp256r1).
* `cert-request`, bytes value, the TLV of a self-signed certificate generated by the requester. Such a certificate follows the certificate format defined in [ndn certificate](http://named-data.net/doc/ndn-cxx/current/specs/certificate-format.html).

Importantly, the requester can define the desired validity time of its certificate which will be issued by the CA later.
To do this, the requester should specify the validity period of the self-signed certificate in the corresponding field as defined in [ndn certificate](http://named-data.net/doc/ndn-cxx/current/specs/certificate-format.html).
If the desired validity period exceeds CA's policy, the certificate request will be rejected.

Data format:
| Field | Description |
|:-----|---------------------:|
| Name | `/<CA-prefix>/CA/NEW/<ParameterSha256Digest>` |
| Content | `ecdh-pub`, `salt`, `request-id`, `status`, A list of `challenge` |
| Signature | Signed by CA's identity key |

* `ecdh-pub`, bytes value, the issuer's ECC public key used for Elliptic-Curve Diffie-Hellman key agreement. The key should be encoded as its raw format without compression. Such a ECC public key should be generated with cryptographically secure pseudo random generator for every NDNCERT session.
* `salt`, bytes value, 64 bits or longer random number. This value will be used in HKDF (HMAC based Key Derivation Function) to generate the symmetric AES key to encrypt the Interest ApplicationParameters and Data Content used in CHALLENGE step.
* `request-id`, bytes value, unique ID assignment for this request instance.
* `status`, non negative integer value, the application status code.

  * STATUS_BEFORE_CHALLENGE = 0,
  * STATUS_CHALLENGE = 1,
  * STATUS_PENDING = 2,
  * STATUS_SUCCESS = 3,
  * STATUS_FAILURE = 4,
  * STATUS_NOT_STARTED = 5

* `challenge`, string value, the name of a challenge that the requester can choose to prove his identity.

#### 2.3.3 TLV Type Number

| Attribute | TLV Type Number (decimal) |  TLV Type Number (hexadecimal) |
|:-:|:-:|:-:|
| ecdh-pub | tbd | tbd |
| cert-request | tbd | tbd |
| salt | tbd | tbd |
| request-id | tbd | tbd |
| status | tbd | tbd |
| challenges | tbd | tbd |
| challenge-id | tbd | tbd |

### 2.4 RENEW step

#### 2.4.1 Specification

RENEW is for a requester to renew its certificate with the CA.
The Interest and Data format in RENEW are almost identical to NEW except for the packet names.
RENEW step works in the same way as in NEW.

#### 2.4.2 Packet Format

Interest format:
| Field | Description |
|:-----|---------------------:|
| Name | `/<CA-prefix>/CA/RENEW/<ParameterSha256Digest>` |
| ApplicationParameters | TLV format of value as defined in 2.3.2 |
| Can Be Prefix | **False** |
| Must Be Fresh | **True** |
| Signature | Signed by the private key whose public key is going to be certified by the CA  |

Data format:
| Field | Description |
|:-----|---------------------:|
| Name | `/<CA-prefix>/CA/RENEW/<ParameterSha256Digest>` |
| Content | TLV format of value as defined in 2.3.2 |
| Signature | Signed by CA's identity key |

### 2.5 CHALLENGE step

#### 2.5.1 Specification

CHALLENGE step is for the requester to prove his/her identity to the CA.
Once approved, the CA will issue the certificate for the requester.

Notice that the payload in ApplicationParameters field in Interest and Content field in Data will be encrypted using the AES-GCM-128 key derived from the ECDH and HDKF in the NEW step.
Importantly, in CHALLENGE step, NDNCERT utilizes AES-GCM's [Authenticated Encryption with Associated Data (AEAD)](https://tools.ietf.org/html/rfc5116) feature: in the encryption process, besides secret key, nonce, plaintext, there is an additional parameter called associated data.
The associated data will not be encrypted but will be used for authentication.
In NDNCERT, we let the request ID to be the associated data in order to cryptographically bind the encryption to a specific request.

#### 2.5.2 Packet Format

Interest format:
| Field | Description |
|:-----|---------------------:|
| Name | `/<CA-prefix>/CA/CHALLENGE/<Request_ID>/<ParameterSha256Digest>` |
| ApplicationParameters | `initial-vector`, `encrypted-payload` |
| Can Be Prefix | **False** |
| Must Be Fresh | **True** |
| Signature | Signed by the private key whose public key is going to be certified by the CA |

* `initial-vector`, bytes value, the IV for AES GCM encryption.
* `encrypted-payload`, bytes value, the AES GCM ciphertext. The encrypted content contains `selected-challenge` and one or more `challenge-parameter`, `challenge-value` pairs
  * `selected-challenge`, string value, the challenge selected by the requester.
  * `challenge-parameter`, string value, the name of parameter required by the selected challenge
  * `challenge-parameter-value`, string value, the value of the parameter.

Data format:
| Field | Description |
|:-----|---------------------:|
| Name | `/<CA-prefix>/CA/CHALLENGE/<Request_ID>/<ParameterSha256Digest>` |
| Content | `initial-vector`, `encrypted-payload` |
| Signature | Signed by CA's identity key |

* `initial-vector`, bytes value, the IV for AES GCM encryption.
* `encrypted-payload`, bytes value, the AES GCM ciphertext. The encrypted content contains following information
  * `status`: non negative integer value, the application status code.

    * STATUS_BEFORE_CHALLENGE = 0,
    * STATUS_CHALLENGE = 1,
    * STATUS_PENDING = 2,
    * STATUS_SUCCESS = 3,
    * STATUS_FAILURE = 4,
    * STATUS_NOT_STARTED = 5

  * `challenge-status`, string value, the challenge status code, specified by the selected challenge implementation.
  * `remaining-tries`, non negative integer value, the remaining times that the requester can send a challenge Interest.
  * `remaining-time`, non negative integer value, the remaining time in unit of second for the requester to finish the challenge.
  * `issued-cert-name`, bytes value, **full** name TLV of the certificate issued by the CA for the requester after the challenge has been successfully accomplished.

#### 2.5.3 TLV Type Number

| Attribute | TLV Type Number (decimal) |  TLV Type Number (hexadecimal) |
|:-:|:-:|:-:|
| initial-vector | tbd | tbd |
| encrypted-payload | tbd | tbd |
| selected-challenge | tbd | tbd |
| challenge-parameter | tbd | tbd |
| challenge-parameter-value | tbd | tbd |
| challenge-status | tbd | tbd |
| remaining-tries | tbd | tbd |
| remaining-time | tbd | tbd |
| issued-cert-name | tbd | tbd |

## 3. Error Handling

This section defines the format for the error messages used in PROBE, NEW, and CHALLENGE steps.
Error messages are not needed in the INFO step because a published INFO packet is considered static and usually will be hosted by a third party repository (e.g., a repo-ng server).

Notice that, in CHALLENGE step, if the challenge already starts and the Interest has a valid and fresh signature, the allowed number of attempts will also be reduced.

When there is an error in the PROBE or NEW step, the CA server should not abort the request and erase the state used for the request.
When there is an error in the CHALLENGE step, the CA will abort the application only when all the allowed attempts are used up or the challenge goes out of time.

### 3.3 Error Message Data Packet Format

Data format:
| Field | Description |
|:-:|:-:|
| Name | Same as the Interest name |
| Content | `error-code`, `error-info` |
| Signature | Signed by CA's identity key |

* `error-code`, non negative integer value, the error code.
* `error-info`, string value, a human-readable string for error detail explanation.

### 3.2 Error Code and Reason

| Error Code | Definition |
|:-:|:-:|
| 1 | Bad Interest Format, used in PROBE, NEW, and CHALLENGE steps when the Interest format is incorrect, e.g., no ApplicationParameters  |
| 2 | Bad Parameter Format, used in PROBE, NEW, and CHALLENGE steps when the Interest ApplicationParameters field is not correctly formed. |
| 3 | Bad Signature or signature info, used in NEW, and CHALLENGE steps when the Interest carries a invalid signature. |
| 4 | Invalid parameters, used in PROBE, NEW, and CHALLENGE step when the input from the requester is not expected. |
| 5 | Name not allowed, used in NEW and CHALLENGE steps when the requested certificate name cannot be assigned to the requester. |
| 6 | Bad Validity Period, used in NEW step when requested certificate has a erroneous validity period, e.g., too long time. |
| 7 | Run out of tries, used in CHALLENGE step when the requester wants to proceed the challenge when he/she already used up all the allowed attempts. |
| 8 | No Available Names, used in PROBE step when CA finds there is no namespaces available based on the PROBE parameters provided. |

#### 3.3.3 TLV Type Number

| Attribute | TLV Type Number (decimal) |  TLV Type Number (hexadecimal) |
|:-:|:-:|:-:|
| error-code | tbd | tbd |
| error-info | tbd | tbd |

## 4. New Certificate Application Protocol

New certificate application contains three steps: PROBE, NEW, and CHALLENGE.

```ASCII
Requester                 CA
   |                       |
   |     (Optionally)      |
   |---------PROBE-------->|
   |<----------------------|
   |                       |
   |---------RENEW-------->|
   |<----------------------|
   |                       |
   |-------CHALLENGE------>|
   |<----------------------|
```

From a requester's perspective:

* Optional PROBE. When CA has a name assignment policy, a requester may need the PROBE step to know the expected name that he/she can obtain based on his/her identity information. Without the PROBE step, a name request may be rejected by the CA.
* NEW. The requester prepares a pair of asymmetric key (e.g., RSASSA-PKCS1-v1_5, ECDSA), use the private key to sign the public key into a self-signed certificate, and start the application by taking NEW step.
* CHALLENGE. The requester selects one challenge among available challenges offered by the CA and finish the in-band or out-of-band identity verification. Once the challenge is accomplished, the certificate will be issued.

From a CA's perspective:

* Optional PROBE. When CA has a name assignment policy, the CA needs to explicitly specify the parameters needed for the PROBE in its profile, which can be downloaded through INFO. In the PROBE step, the CA takes the parameters from the requester as input and generate an available name for the requester.
* NEW. The CA verifies the self-signed certificate from the requester and collects all the available challenges back to the requester.
* CHALLENGE. According to the challenge selected by the requester, the CA sets up the challenge and verifies the requester's ownership of the identity.

### 4.1 Sub CA Redirection

Utilizing PROBE redirection extension, a CA can redirect its requesters to a sub CA.

```ASCII
Requester                 CA_1
   |                       |
   |---------PROBE-------->|
   |<----------------------|
                                   CA_2
   |---------------INFO------------>|
   |<-------------------------------|
   |                                |
   |   New Certificate Application  |
```

After retrieving `CA_2`'s profile, the requester should

* use the certificate SHA256 digest obtained from the PROBE Data packet replied by `CA_1` to verify the certificate field in the INFO profile of `CA_2`.
* use the public key in the `CA_2` profile's `certificate` field to verify the signature of the INFO Data packet replied by `CA_2`.

`CA_1` should be aware of the certificate update on `CA_2` so that the SHA256 digest of `CA_2`'s certificate is always updated.

## 5. Renewal Protocol

Certificate renewal contains two steps: RENEW and CHALLENGE.

```ASCII
Requester                 CA
   |                       |
   |---------RENEW-------->|
   |<----------------------|
   |                       |
   |-------CHALLENGE------>|
   |<----------------------|
```

From a requester's perspective:

* RENEW. The requester prepares a (new) pair of asymmetric key (e.g., RSA, ECC), use the private key to sign the public key into a self-signed certificate, and start the application by taking NEW step.
* CHALLENGE. The requester selects one challenge among available challenges offered by the CA and finish the in-band or out-of-band identity verification. Once the challenge is accomplished, the certificate will be issued.

From a CA's perspective:

* RENEW. The CA verifies the self-signed certificate from the requester and collects all the available challenges back to the requester.
* CHALLENGE. According to the challenge selected by the requester, the CA sets up the challenge and verifies
  * the requester already owns a certificate issued by the CA or
  * the requester's ownership of the identity.

## 6. Revocation Protocol

Certificate revocation can be triggered by

* The CA who has issued the certificate
* The owner of the certificate
* Any one who can prove the ownership of the private key that is corresponding to the public key in the certificate.
