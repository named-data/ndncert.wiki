NDN Certificate Management Protocol (NDNCERT)
=============================================

Contents
--------

* [1. Overview](#1)
* [2. Certificate Application/Issuance](#2)

  * [2.1 Overview of NDNCERT Certificate Application/Issuance](#2-1)
  * [2.2 Warm Start and Cold Start](#2-2)
  * [2.3 Packet Format](#2-3)

* [3. Certificate Renewal](#3)

* [4. Certificate Revocation](#4)

<a name="1"></a>

## 1. Overview

In Named Data Networking (NDN), to generate Data packets with legitimate names and verifiable signatures, an application (producer) needs to obtain a name and a certificate for that name.
With trust anchors, an entity could apply for a certificate
from a trusted certificate signer, which can be processed either
manually or through automated means.
NDN certificate management protocol (NDNCERT) enables automatic certificate management in NDN, including
 * certificate application/issuance,
 * certificate renewal
 * certificate revocation
 * identity verification for certificate management operations.

Furthermore, NDNCERT enables an entity to easily manage its sub-namespaces and their corresponding certificates, allowing a namespace owner to manage its owned devices and services in a clearer and more secure way.
For example, a entity who owns namespace `/ucla/cs/zhiyi` can derive sub-namespace `/ucla/cs/zhiyi/mobile-phone` to his phone and `/ucla/cs/zhiyi/home` to his smart home controller.

Note that NDNCERT does not impose any specific trust model or trust anchors.
While the primary use case of the developed protocol is to manage NDN testbed certificates, it can be used with any other set of global and local trust anchors.

This specification provides details and packet formats to request certificates, create certificates after one of the validation mechanism, and how the issued certificate is retrieved by the original requester.

<a name="2"></a>

## 2. Certificate Application/Issuance

<a name="2-1"></a>

### 2.1 Overview of NDNCERT Certificate Application/Issuance

In NDN any node can take a role of certificate issuer/signer, managing certificates in the designated namespace.
There are mainly two kinds of issuer:

  * A self-signed local trust anchor for the namespace.
  * A delegated certificate for the namespace.

The following diagram illustrates the main process for a issuer to perform new certificate issuance.
There are mainly three processes in certificate application.

  * **`PROBE` Interest for Sub Namespace Assignment**

    The certificate requester first sends an interest called `PROBE` to ask for an available namespace from the issuer.
    PROBE Interest can carry information that is used for issuer to decide the namespace assignment.
    The issuer will reply an available namespace to certificate requester.

  * **`NEW` Interest to Start a New Certificate Application**

    The certificate requester first prepare a pair of asymmetric key (existing key pair or newly generated key pair) with the name obtained in the previous step and send a `NEW` interest to the issuer to start an application.
    When the issuer receives the `NEW` Interest, the issuer will collect all available out-of-band or in-band identity verification methods (called challenge) according its own policy and reply the challenge list and a unique application ID to the requester.

    Notice that the issuer will start keeping requester's application instance at this time point.

  * **`SELECT` Interest for Challenge Selection**

    The certificate requester then selects one challenge and send a `SELECT` Interest to notice the issuer which challenge has been selected.
    After receiving SELECT Interest, the issuer will perform the challenge for requester.

  * **`VALIDATE` Interest to Finish Challenge**

    During the process or after finishing the selected challenge, the request would send `VALIDATE` Interest to pass required information to the issuer and finish the identity verification.
    Once the challenge result is verified by the issuer, the issuer will sign the certificate.

  * **`DOWNLOAD` Interest for New Certificate Download**

    Once certificate requester knows the certificate has been signed by the issuer.
    Requester can fetch the certificate using `DOWNLOAD` Interest.


```
        certificate requester                        CA
                  |               PROBE               |
                  | --------------------------------> |
                  |                                   |
                  |                        Get an available namespace
                  |               Data                |
                  | <-------------------------------- |
                  |                                   |
         Generate key pair                            |
   Generate certificate request                       |
                  |                NEW                |
                  | --------------------------------> |
                  |                                   |
                  |                           Prepare challenge list
                  |                            Generate request ID
                  |               Data                |
                  | <-------------------------------- |
                  |                                   |
          select challenge                            |
                  |              SELECT               |
                  | --------------------------------> |
                  |                                   |
                  |                            Perform Challenge
                  |               Data                |
                  | <-------------------------------- |
                  |                                   |
           Perform Challenge                          |
                  |             VALIDATE              |
                  | --------------------------------> |
                  |                                   |
                  |                              Check Challenge .....+
                  |                                   |               V
                  |                                   |         Verify result
                  |               Data                |               V
                  | <-------------------------------- |<.... If valid, issue cert
                  |                                   |    Otherwise, return status
                  |                                   |
       Requester sends more VALIDATE to finish challenge if needed.
                  |                                   |
                  |              DOWNLOAD             |
                  | --------------------------------> |
                  |                Data               |
                  | <-------------------------------- |
```

<a name="2-2"></a>

### 2.2 Warm Start and Cold Start

#### **Warm Start**

Warm start means that the requester trusts the issuer in advance, which means the requester has already installed the issuer's certificate.
The use case of warm start is mainly where the issuer is well-known, e.g., NDN Testbed Certificate Authority, UCLA Official Certificate Authority.
In warm start scenarios, the challenge is usually **single-direction**: the challenge is used to verify a requester's identity or legality.


#### **Cold Start**

Cold start means that the requester does not have issuer's certificate pre-installed.
The use case of cold start is when there is no way for requester to trust the issuer, e.g., in Internet of Things (IoT) scenarios, when a new device is bought, the device does not have pre-defined knowledge of its future home system.
In warm start scenarios, the challenge is supposed to be **double-direction**: the challenge is for the requester to verify the issuer and at the same time, the issuer can verify requester's identity.

<a name="2-3"></a>

### 2.3 Packet Format

#### 2.3.1 PROBE Interest and Replied Data

- Interest Format

  ```
  Name: /<CA-prefix>/CA/PROBE/[PlaceHolder]
  Parameters: Info for sub-namespace assignment
  Signature: Not required
  Must Be Fresh: True
  ```

- Data Format

  ```
  Name: Same as PROBE Interest Name
  Content: JSON File
  Signature: Signed by CA's identity key
  ```
  JSON format:

    * "name": assigned sub-namespace (appears when PROBE Interest carries Parameters).
    * "ca-config": ca configuration content (appears when PROBE Interest ends with CA/PROBE/INFO).


- Instructions

  In warm start scenario, the PlaceHolder is the digest value of Interest Parameters Field and the required information for sub-namespace assignment is placed into the Interest Parameters Field.

  Notice that the required information is different from issuer to issuer, and for requester to properly give the information, human interaction is usually needed.
  For example, the command line user interface or graphic user interface can prompt `please input your email address.`

  In cases where human interaction is impossible or hard, e.g., when a constrained IoT board is applying for a certificate, the sub-namespace assignment step can be omitted.

  In cold start scenario, given the requester has no idea how to perform the sub-namespace assignment, this step can be omitted.

  One special case of PROBE Interest is `/<CA-prefix>/CA/PROBE/INFO` (with no Interest Parameters Field).
  With this special PROBE Interest, a requester can fetch the information of the issuer, including the certificate, the requirement of certificate application, and so on.
  This Interest is recommended if the requester has not talked with the issuer before.

  Another special case of PROBE Interest is `/ndn/CA/PROBE/INFO` (with no Interest Parameters Field).
  This is used in local area network, e.g., smart home WiFi network.
  This Interest is supposed to be a **broadcast** Interest and this Interest can discovery the available issuer(s) in the local network.

- Examples of `PROBE` Interest and Data Exchange

  * Issuer `/ndn/edu/ucla` requires user to use email address for sub-name assignment

    ```
    Interest:
    Name: /ndn/edu/ucla/CA/PROBE/9A39DC3...
    Parameters: "zhiyi@cs.ucla.edu"

    Data:
    Name: /ndn/edu/ucla/CA/PROBE/9A39DC3...
    Content:
    {
    "name": "/ndn/edu/ucla/zhiyi"
    }
    ```

  * The requester sends `/ndn/PROBE/INFO`

    ```
    Interest:
    Name: /ndn/CA/PROBE/INFO

    Data:
    Name: /ndn/CA/PROBE/INFO
    Content:
    {
    "ca-config": {
      "ca-prefix": "/zhiyi-home/controller/CA"
      "probe": "false"
      "certificate": "Bv0CJAcsCANuZG4IBXNpd..."
    }
    }
    ```

#### 2.3.2 NEW Interest and Replied Data

- Interest Format

  ```
  Name: /<CA-prefix>/CA/NEW/[ECDH_Requester_PubKey]/[SignedInterestParameters_Digest]
  SignedInterestParameters:
    Parameters: Certificate Request (Self-signed Certificate)
  InterestSignatureValue: Signed by the private key associated with the public key in the cert
  Must Be Fresh: True
  ```

- Data Format

  ```
  Name: Same as NEW Interest Name
  Content: JSON File
  Signature: Signed by CA's identity key
  ```

  JSON format:

    * "ecdh-pub": Issuer's public key used for Elliptic-Curve Diffie-Hellman key agreement.
    * "request-id": Unique ID assignment for this request instance
    * "status": The application status code.

      - 1: WAIT_SELECT
      - 2: WAIT_VALIDATE
      - 3: WAIT_DOWNLOAD
      - 0: FINISHED

    * "challenges": A challenge list from which the requester can select. The list is in the format of `/challenge1/challenge2/challenge3/...`

- Instructions

  In the `NEW` Interest and Data exchange:

    * The requester and the issuer follow Elliptic-Curve Diffie-Hellman (ECDH) protocol and negotiate a shared secret key for future use.

    * The requester provides its self-signed certificate so that later if identity verification succeeds, the issuer can use issuer's key to sign the requester's public key and issue the certificate.

    * In the self-signed certificate, the requester can specify the validity period based on its needs; however, the validity period cannot exceed the maximum value pre-defined by the issuer. If exceeds, the issuer will modify the validity period to the maximum value.
    This enables requesters to get ephemeral certificates.

  Regarding the public parameters used for ECDH process, there are two options:

    * Global default public parameters: Elliptic Curve NIST p-256 (providing 128 bits security)

    * Customized public parameters can be placed into issuer's configuration. 
      The information is obtained by the issuer with `PROBE` Interest `/<CA-Prefix>/CA/PROBE/INFO` or `/ndn/CA/PROBE/INFO` if enabled.
      In cold start scenarios, the requester cannot verify the issuer's configuration, but this will not damage because when performing double-direction challenge, if the issuer cannot prove its identity, the requester will abandon all the state related to this application.

- Examples of `NEW` Interest and Data Exchange

  * Example 1

    ```
    Interest:
    Name: /ndn/edu/ucla/CA/NEW/06a49.../9DC3HZ...
    SignedInterestParameters:
      Parameters: Bv0C7wcuCANuZG4IA...
    InterestSignatureValue: ...

    Data:
    Name: /ndn/edu/ucla/CA/NEW/06a49.../9DC3HZ...
    Content:
    {
    "ecdh-pub": "07d60..."
    "request-id": "1209381203"
    "status": 1
    "challenges": "/Email/PIN/SharedSecret"
    }
    ```

#### 2.3.3 SELECT Interest and Replied Data

- Interest Format

  ```
  Name: /<CA-prefix>/CA/SELECT/[Request_ID]/[SignedInterestParameters_Digest]
  SignedInterestParameters:
    Parameters: AES(JSON File)
  InterestSignatureValue: Signed by the private key paired with the public key in Certificate Request
  Must Be Fresh: True
  ```

  JSON Format:

    * "selected-challenge": The challenge selected by the `SELECT` Interest
    * other attributes specified by the implementation of selected challenge

- Data Format

  ```
  Name: Same as SELECT Interest Name
  Content: AES(JSON File)
  Signature: Signed by CA's identity key
  ```

  JSON format:

    * "request-id": Unique ID assignment for this request instance
    * "status": The application status code.

      - 1: WAIT_SELECT
      - 2: WAIT_VALIDATE
      - 3: WAIT_DOWNLOAD
      - 0: FINISHED

    * "selected-challenge": The challenge selected by the `SELECT` Interest
    * "challenge-status": The challenge status code, specified by the selected challenge implementation.

- Instructions

  In `SELECT` Interest, the selected challenge name and the parameters provided by the requester will be encrypted with AES.
  In `SELECT` Data, the whole content will be encrypted with AES.
  The AES key is the shared secret negotiated from the ECDH in `NEW` Interest and Data exchange.

#### 2.3.4 VALIDATE Interest and Replied Data

- Interest Format

  ```
  Name: /<CA-prefix>/CA/VALIDATE/[Request_ID]/[SignedInterestParameters_Digest]
  SignedInterestParameters:
    Parameters: AES(JSON File)
  InterestSignatureValue: Signed by the private key paired with the public key in Certificate Request
  Must Be Fresh: True
  ```

  JSON Format:

    * "selected-challenge": The challenge selected by the `SELECT` Interest
    * other attributes specified by the implementation of selected challenge

- Data Format

  ```
  Name: Same as VALIDATE Interest Name
  Content: AES(JSON File)
  Signature: Signed by CA's identity key
  ```
  
  JSON format:

    * "request-id": Unique ID assignment for this request instance
    * "status": The application status code.

      - 1: WAIT_SELECT
      - 2: WAIT_VALIDATE
      - 3: WAIT_DOWNLOAD
      - 0: FINISHED

    * "selected-challenge": The challenge selected by the `SELECT` Interest
    * "challenge-status": The challenge status code, specified by the selected challenge implementation.

#### 2.3.5 DOWNLOAD Interest and Replied Data

- Interest Format

  ```
  Name: /<CA-prefix>/CA/DOWNLOAD/[Request_ID]
  Must Be Fresh: True
  ```

- Data Format

  ```
  Name: Same as DOWNLOAD Interest Name
  Content: Embedded issued certificate
  Signature: Signed by CA's identity key
  ```


<a name="3"></a>

## 3. Certificate Renewal

TBD

<a name="4"></a>

## 4. Certificate Revocation

TBD