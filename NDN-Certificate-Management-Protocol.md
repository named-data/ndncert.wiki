NDN Certificate Management Protocol (NDNCERT)
=============================================

NDN certificate management protocol (NDNCERT) enables automatic certificate management in
NDN. In Named Data Networking (NDN), every entity should have corresponding identity
(namespace) and the corresponding certificate for this namespace. Moreover, entities need
simple mechanisms to manage sub-identities and their certificates. NDNCERT provides flexible
mechanisms to request certificate from a certificate authority(CA) and, as soon as certificate
is obtained, mechanisms to issue and manage certificates in the designated namespace. Note that
NDNCERT does not impose any specific trust model or trust anchors.  While the primary use case
of the developed protocol is to manage NDN testbed certificates, it can be used with any other
set of global and local trust anchors.

This specification provides details and packet formats to request certificates, create
certificates after one of the validation mechanism, and how the issued certificate is retrieved
by the original requester.

Contents
--------
* [1. Overview](#overview)
* [2. Packet Format](#packet)
* [3. Security Consideration](#security)
* [4. Challenge Design Guide](#challenge)

## 1. Overview

In NDN any node can take a role of CA, managing certificates in the designated namespace.
There are mainly two kinds of CA:

  * A self-signed local trust anchor for the namespace.
  * A delegated certificate for the namespace.

The following diagram illustrates the main process for CA to perform certifiate signing.
There are mainly three processes in certificate application.

  * **Sub namespace assignment**

    The end entity first sends an interest called PROBE to ask for an available namespace from CA.
    The CA will reply an available namespace to end entity.

  * **New certificate application**

    With the namespace got from last step, the end entity then generate an asymmetric key pairs
    with the name and send a NEW interest to CA to apply for a certificate.  The NEW interest
    contains a self-signed certificate.  When CA receives the NEW command, the CA will collect
    all available challenge choices according its own policy and reply this challenge list and a reqeust ID to
    end entity.

    Notice that CA will keep end entity's request instance at this time point and generate a unique ID for request.
    After NEW interest, user only need to put this ID to specific interest component and sign the interest with the certificate corresponding key.

  * **Challenge selection and validation**

    End entity then selects one challenge and send a _POLL command to notice CA which challenge
    has been selected by end entity. CA will query the out-of-band validation results and
    answer a data which contains the validation status. Once the challenge result is verified
    by CA, CA will publish the certificate.

Notice that whether the end entity should perform **sub namespace assignment** step or not
depends on CA's policy, which means end entity should know CA's policy first. To realize it,
developers should define it in the CA module. Those CAs for a big number of identities may want
to use the sub namespace assignment to avoid name conflicts.

To verify the user's identity, at least one `out-of-band validation` is required. e.g. send
email challenge for a user, or input the token for a device.

As a concrete example, a end entity want to apply for a namespace under `/ndn/edu/ucla/`. The
end entity first select NDN testbed CA module as the target CA module. Once the module is
selected, the end entity gets CA's policy for certificate application.  The policy requires
that user should use PROBE before NEW and NDN testbed CA only accepts email challenge.  In the
policy, it is also required that to perform PROBE, end entity should use its email address as
the Probe-Info. End entity first send a PROBE interest, which contains its email address
`zhiyi@cs.ucla.edu`. Then end entity would get the data back. From data content, end entity
gets an available namespace `/ndn/edu/ucla/cs/zhiyi`.  With the namespace, end entity then
generates an asymmetric key pair `/ndn/edu/ucla/cs/zhiyi/KEY/[key-id]` and a self-signed
certificate `/ndn/edu/ucla/cs/zhiyi/KEY/[key-id]/self/[cert-version]`.  After that, end entity
sends the self-signed certificate to NDN testbed CA through NEW interest and fetch a Data
packet back.  The data contains a list of available challenges.  In this NDN testbed case,
there is only email challenge in the list.  End entity then send a POLL interest command. In
POLL interest, end entity puts its email address `zhiyi@cs.ucla.edu` to challenge-info.  CA
will send a challenge email to this address.  Once end entity click the link in the challenge
email, the challenge is finished and CA will sign the certificate for end entity.


                    end entity          _PROBE               CA
                         | --------------------------------> |
                         |                                   |
                         |                        Get the available namespace
                         |               Data                |
                         | <-------------------------------- |
                         |                                   |
                Generate key pair                            |
          Generate self-signed certificate                   |
                         |                                   |
                         |               _NEW                |
                         | --------------------------------> |
                         |                                   |
                         |                           Generate available challenge list
                         |                      Store request instance and Generate request ID
                         |               Data                |
                         | <-------------------------------- |
                         |                                   |
         +...... select challenge                            |
         .               |                                   |
         .               |                                   |
         V               |                                   |
    Perform Challenge    |              _POLL                |
     or provide info....>| --------------------------------> |
                         |                                   |
                         |                         Query the challenge result .....+
                         |                                   |                     .
                         |                                   |                     V
                         |                                   |               Verify result
                         |                                   |                     .
                         |                                   |                     V
                         |               Data                |         If valid, publish certificate
                         | <-------------------------------- |<.....If not finished, generate status code
                         |                                   |         If invalid, generate error code
                                          ...
                    End entity send one or more POLL to finish challenge.
            End entity can also send POLL to check status until the challenge is done
                                          ...
                         |                                   |
                         |       Interest to fetch cert      |
                         | --------------------------------> |
                         |                Cert               |
                         | <-------------------------------- |


Certificate renew is the same as the certificate application.  Besides using _NEW interest to
renew certificate, CA can define other strategy for renewal.  For root CA like NDN testbed, it
requires end entities to use email address for challenge.  In this case, NDN testbed CA can use
email to notice end entities whose certificates will expire and provide a button for renewal in
email, so that there is no need for user to send NEW interest.

The protocol mainly defines:

  * **Sub namespace assignment**

  User sends a `_PROBE` interest to CA to get itself a namespace or want to know the CA
  information.  If user wants to get an available namespace, the probe information should be
  set as CA requires.  For example, CA may require user to use email address as probe
  information.  CA will reply a data packet which contains a JSON file, in which a namespace
  assigned by CA and available CA information will be included.

    Example:

          end entity                                                           CA
             |                                                                 |
             |                    _PROBE: Probe information                    |
             | --------------------------------------------------------------> |
             |                                                                ...
             |           JSON{Namespace, ...}, upper-namespace-signature       |
             | <-------------------------------------------------------------- |
             |                                                                 |

  * **New certificate application**

  User sends a `_NEW` interest to CA to request a new certificate.  The interest command will
  carry a self-signed certificate. CA will answer a data packet which contains a JSON file. A
  set of validation challenge choices is included. Also CA will store the request instance and put a Request-ID to the json file.

    Example:

         end entity                                                           CA
            |                                                                 |
            |                      _NEW: Self-signed-cert                     |
            | --------------------------------------------------------------> |
            |                                                                ...
            |              JSON{Request-ID, A set of challenges, ...},        |
            |                     upper-namespace-signature                   |
            | <-------------------------------------------------------------- |
            |                                                                 |

  * **Challenge selection and validation**

  User sends a `_POLL` **command interest** to CA to inform which challenge have been finished
  or will be performed or to check the certificate issuing status.  Some challenges may also
  take use of the Challenge-Info component in the interest.  This component provides a safe
  message transfer between user and CA.  For example, for email challenge, this field can carry
  user's email address, and for PIN challenge, this field can carry user's PIN code.  CA will
  reply user with a data packet which contains a JSON file, in which certificate issuing status
  and challenge validation status will be included.

    Example:

        end entity                                                           CA
            |                                                                 |
            |          _POLL: Request-ID, Challenge-ID, Challenge-Info,       |
            |                          Cert-signature                         |
            | --------------------------------------------------------------> |
            |                                                                ...
            |           JSON{Request-ID, status, challenge status, ...},      |
            |                   upper-namespace-signature                     |
            | <-------------------------------------------------------------- |
            |                                                                 |

## 2. Packet Format

The packet formats in NDNCERT.

### 2.1 Assign namespace packet exchange[`optional`]

#### 2.1.1 _PROBE interest packet

- Interest command parameters:

  * Command Type `_PROBE`
  * Probe information

- MustBeFresh field must be set

- Verification

  No requirements.

- Interest naming convention

  The interest name format is as follow:

       /CA-prefix/_PROBE/<Probe Information>
                 \      /\                 /
                  -—  --  -------  --------
                    \/           \/
            Command Type     User provides a name or a email address

- Example of PROBE interest

  * If /ndn/edu/ucla/ CA module requires user to use email address for probe, a PROBE interest
    can be:

          /ndn/edu/ucla/_PROBE/zhiyi@cs.ucla.edu

  * If /ndn/edu/ucla/cs/zhiyi CA module requires user to use a plain string for probe:

          /ndn/edu/ucla/cs/zhiyi/_PROBE/my-macbook

#### 2.1.2 Data packet answering _PROBE

- Verification

  When received, several parts need to be verified to ensure authentication:

  * The data name is the same with the interest sent
  * CA signature must be verified

- Data structure:

  Part of the data structure is as follow:

                                 +--------------------------+
                                 |          Content         |
                                 |+------------------------+|
                                 ||        JSON File       ||
                                 |+------------------------+|
                                 +--------------------------+
                                 |       SignatureInfo      |
                                 +--------------------------+
                                 |       SignatureValue     |
                                 +--------------------------+

- JSON format

  * Identifier: The namespace assigned by CA to end entity based on the hint information
  * CA-info: A link to where CA pubish its statement and policy

- Example of JSON

  The example is as follow:

        Example #1
        {
          "Identifier": "/ndn/edu/ucla/cs/zhiyi",
          "CA-Info": "/ndn/edu/ucla/cs/www/ca/information.html"
        }

        Example #2
        {
          "Identifier": "/ndn/edu/ucla/cs/zhiyi/my-macbook”,
          "CA-Info": ""
        }

### 2.2 New certificate application packet exchange

#### 2.2.1 _NEW interest packet

- Interest parameters
  * Command Type `_NEW`
  * User self-signed Certificate
  * a signature signed by old certificate private key: For certificate renewal when user wants
    to change key pair.

- MustBeFresh field must be set

- Verification

  When received, several parts need to be verified to ensure authentication:
  * self-signed certificate signature must be verified
  * For certificate renewal and key pair change at same time:
    * Valid signature
    * The signature key matches the certificate name
    * The old certificate still not expires

- Interest naming convention

  The interest name format for new certificate and certificate renewal is as follow

      /CA-prefix/_NEW/<self-signed-certificate>/
                \    /\                        /
                 -  -  ----------  ------------
                  \/             \/
           Command Type  Certificate component

- Example of PROBE interest

  * To apply a certificate from /ndn/edu/ucla/ CA, a NEW interest can be:

          /ndn/edu/ucla/_NEW/Bv0DhQdHCANuZG4...xqt5S2+4= (self-signed certificate)

#### 2.2.2 Data packet answering _NEW
- Verification

  When received, several parts need to be verified to ensure authentication:
  * The data name is the same with the interest sent
  * CA signature must be verified

- Data structure:

  Part of the data structure is as follow:

                          Parts of the reply data packet of _NEW command
                                 +--------------------------+
                                 |          Content         |
                                 |+------------------------+|
                                 ||        JSON File       ||
                                 |+------------------------+|
                                 +--------------------------+
                                 |       SignatureInfo      |
                                 +--------------------------+
                                 |       SignatureValue     |
                                 +--------------------------+

- JSON format
  * Status: The application status.
  * Request-ID: The unique ID of the request
  * Challenges: A challenge list from which the end entity can select one to go to next step
  * Challenge
    * Challenge-Type: The identifier of the challenge
    * Challenge-Instruction: The instruction to go on verification

- Example of JSON

  The example is as follow:

        Example #1
        {
          "Status": "pending",
          "Request-ID": "1209381203",
          "Challenges": [
            {
              "Challenge-Type": "PIN",
              "Challenge-Instruction": "ask ca administrator for PIN code"
            },
            {
              "Challenge-Type": "Email",
              "Challenge-Instruction": "provide email address to CA in Poll request"
            }
          ]
        }

### 2.3 Challenge selection and validation packet exchange

#### 2.3.1 _POLL interest packet

- Interest command parameters:
  * Command Type `_POLL`
  * Request ID in JSON format
  * Challenge ID
  * Challenge related information in JSON format

- MustBeFresh field must be set

- Interest Signature
  * Signature must be signed by `user certificate key`

- Verification

  When received, several parts need to be verified to ensure authentication:
  * Certificate signature must be verified
  * Signature must match the request ID

- Interest naming convention

  The interest name format is as below:

        /CA-prefix/_POLL/{"Request-ID": "1209381203"}}/<ChallengeID>/{"Param1": "<param1>", ...}/[Signature components]
                  \     /\                           /\                                        /
                   —  --  -------------  ------------  ------------------  --------------------
                    \/                 \/                                \/
               Command Type       Request ID          Select a challenge and provide related info

- Example of PROBE interest

  * If /ndn/edu/ucla/ CA module requires user to use email address for challenge, a POLL interest can be:

          /ndn/edu/ucla/_POLL/{"Request-ID":"111"}/EMAIL/{"Email-Address":"zhiyi@cs.ucla.edu"}/...
                                                     |        |
                                                     v        |
                             Indicates using email challenge  |
                                                              |
                                                              v
                                         User's email address to receive challange email

  * If /ndn/edu/ucla/cs/zhiyi CA module can accept PIN challenge, a POLL interest can be:

          /ndn/edu/ucla/cs/zhiyi/_POLL/{"Request-ID":"111"}/PIN/{"PIN-Code":"1234"}/...
                                                            |        |
                                                            v        |
                                  Indicates using PIN code challenge |
                                                                     |
                                                                     v
                                                        The hash value of the PIN code

#### 2.3.2 Data packet answering _POLL

- JSON format

  * Status: The application status.
  * Challenge-Type: The identifier of the challenge
  * Challenge-Status: The challenge validation status
  * Challenge-Instruction: The instruction to go on verification

- Example of JSON

  The example is as follow:

        Example #1
        {
          "Status": "verifying",
          "Challenge-Type": "Email",
          "Challenge-Status": "pending",
          "Challenge-Instruction": "Please provide your code given in email"
        }

        Example #2
        {
          "Status": "success",
          "Challenge-Type": "Email",
          "Challenge-Status": "valid",
          "Challenge-Instruction": "",
          "Certificate": "/ndn/edu/ucla/111"
        }

        Example #3
        {
          "Status": "failure",
          "Challenge-Type": "Email",
          "Challenge-Status": "invalid"
          "Challenge-Instruction": "Email challenge timeout. You can input your email address again to restart verification"
        }

### 2.4 Error JSON

  When there is error caused by end entity, CA will reply a error json within the data.

  - JSON format

  * Status: The application status. Here it can only be error.
  * Error-Info: The error information.

  The example is as follow

        Example #1
        {
          "Status": "error",
          "Error-Info": "Invalid Poll packet signature"
        }

        Example #2
        {
          "Status": "error",
          "Error-Info": "Invalid self-signed certificate in NEW packet"
        }

## 3. Security Consideration

### 3.1 Threat Model

As a service in ndn, the protocol's threat model is different from the Interet threat model.
There are two "channels" for a ndn cert management CA to interact with outside.

  * The interest-data channel between CA and user.
  * A challenge validation channel to validate the user's identity out of band.

        +--------+         Interest           +---------+   Query    +-----------+
        |        | -------------------------> |         | .........> |   Where   |
        |  User  |           Data             |CA Server|   Result   | challenge |
        |        | <------------------------- |         | <......... |  happens  |
        +--------+                            +---------+            +-----------+

The protocol aims to be secure against all kinds of attacks on any channel. The protocol needs
to protect from the network layer attacks also the application layer attacks. We need to
account for

  * Man-in-the-middle attack
  * Denial-of-service attack

The Interest and Data exchange safety is ensured by NDN trust schema.  Notice that the
interest-data exchange can protect the information from interception because the user can check
the name of data packet to ensure that interest is not tampered.

The channel is safe when:

  * User builds up prior trust to CA

    Prior trust is of vital importance to defense MitM attack.  Once build up the trust
    directly between user and CA, there is no chance for third party MitM attack.

  * End entity side strictly verifies the signature
  * End entity side strictly check the Data name with the interest name
  * CA side strctly verfies the signature and self-signed certificate

For the out-of-band challenge validation channel, it is CA server's responsibility to design
and build up a safe environment.

### 3.2 Denial of service consideration

As a certificate service running over NDN, requests from user will require CA server to perform
a few potentially expensive operations.  To mitigate the attacks, CA servers can take the
similar strategy as that in TCP/IP network.  CA servers can take a proper rate limits.  Also CA
servers can strictly check the interest request component.  An interest request without
encryprion or without a good self-signed certificate can be ignored.

### 3.3 MitM consideration: Trust CA before certificate management

- User and Root CA

  User must have prior trust of Root CA certificate

  * Root CA certificate can be pre-installed to user's keychain.
  * Root CA certificate can be installed to end entity manually.

- User and Sub-namespace CA

  It is user's responsibility to ensure that sub-namespace user must have prior trust of CA
  certificate

  * NDNCERT provides a mechanism for sub-namespace user to get
    sub-namespace certificate

    1. User should indicate a trust repository to fetch CA certificate. e.g. a trust NDNS or a
       private repo. The default trust repository is NDN testbed root CA.
    2. The end entity will send an interest with the sub namespace and link object to fetch the
       sub-namespace certificate.
    3. Verify the certificate and install.

  * Sub-namespace CA certificate can be installed to sub-namespace user manually.

### 3.4 Signature and Signature Validation

- Signed Interest
  * `_POLL` interest command from user must be signed with the certificate key.

- Signed Data
  * All the data from CA must be signed with the related upper level certificate.

    For example:

        For the command _NEW to apply for /ndn/edu/ucla/cs/zhiyi,
          the data should be signed by certificate of the namespace /ndn/edu/ucla/cs.
        For the command _PROBE to ask for available namespace under /ndn/edu/ucla/remap,
          the data should be signed by certificate of the namespace /ndn/edu/ucla/remap.
        For the command _POLL to check status of issuing certificate for /ndn/edu/ucla/cs/zhiyi,
          the data should be signed by certificate of the namespace /ndn/edu/ucla/cs.

- Signature validation
  * All the signed interests and all the data packets must be verified. If signature is
    invalid, the packet must not be used.

### 3.5 Encryption and Decryption

Encrption and decryption mainly applys to the safe challenge information part in _POLL
interest.


## 4. Challenge Design Guide

This section will introduce how Challenge Module should perform the challenge and in which way should Challange Module collaborate with CA.
Also two concrete challenge module examples will be illustrated; these two modules have been implemented in NDNCERT.

### 4.1 How to perform a challenge

The goal of a challenge is to verify end entity's possession of some resources like an email address or ability to contact directly with CA.
In the main picture of NDNCERT, after end entity send a NEW interest to CA, CA would provide a list of Challenges in reply.
User would then select one challenge type from it and notice CA in the following POLL interest.
Challenge module should take use one or more POLL interest and Data exchange to finish the challenge.

As mentioned in the section 2.3.1, there is a component called `ChallengeInfo` in POLL interest name.
This `ChallengeInfo` is used for end entity to provide required information to Challenge Module.
Also there is a JSON field called `challenge-instruction` mentioned in section 2.3.2.
This `challenge-instruction` is used by Challenge Module to give instruction to end entity.

With interest name component `ChallengeInfo` and json field `challenge-instruction`, Challenge Module can talk directly with end entity.
End entity have no clue what should be put in `ChallengeInfo`, so it is Challenge Module who should explicitly notice end entity.
Challenge Module should give the very first instruction in the answering data to NEW interest.

### 4.2 Email-based Challenge Example

The core idea in Email-based Challenge Module (ChallengeEmail) is to verify end entity's
possession of a valid Email Address.

The main process will be explained with a concrete example: end entity wants to get a namespace certificate from a NDN testbed CA /ndn/edu/ucla.

- Before Challenge Setup

  If a CA would like to provide ChallengeEmail as a available challenge.  Once CA receives a
  NEW interest, CA should add the Email Challenge item to the challenge list.
  As mentioned in section 2.2.2, there are two JSON field `Challenge-Type` and `Challenge-Instruction` for each challenge item.
  Challenge Module should provide these two information.

  For example, CA `/ndn/edu/ucla` receives a NEW interest `/ndn/edu/ucla/_NEW/[Self-signed Cert]`. CA then return a JSON file which includes a challenge item like:

       "Challenge-Type": "EMAIL"
       "Challenge-Instruction": "Please provide your email address."

- Challenge Setup

  Once end entity send an Interest packet indicating ChallengeEmail is selected as the
  verification method, CA will let ChallengeEmail to handle the `ChallengeInfo` component.
  ChallengeEmail will get the Email address from POLL interest and send a
  series of random number to the Email address. Notice that ChallengeEmail will keep the
  number in CA.

  In the example, user sends a interest `/ndn/edu/ucla/_POLL/{"Reuqest-ID":"111"}/EMAIL/{"Address":"zhiyi@cs.ucla.edu"}/[signature parts]`.
  CA would express the email address to ChallengeEmail and ChallengeEmail will send a email to zhiyi@cs.ucla.edu containing a random number, for example, 123.
  In the replying data, the JSON file contains a part like:

       "Challenge-Instruction": "Please check your email address and provide the code."

- Challenge Verification

  End entity should check their email address and get the challenge value.  The verification
  will be done once end entity sends the number to CA in the POLL interest.  On CA side, CA
  will express the challenge value to ChallengeEmail. ChallengeEmail will check the value and finish challenge.

  In our example, user check zhiyi@cs.ucla.edu and get the verification code 123.
  Then he provide the number to CA in the following interest `/ndn/edu/ucla/_POLL/{"Reuqest-ID":"111"}/EMAIL/{"Verification-Code:123"}/[signature parts]`.
  CA will express 123 to ChallengeEmail.
  In the answering JSON file, it contains:

      "Challenge-Instruction": "Challenge is done."
      "Certificate-Path": "/ndn/edu/ucla/CERT/001"

An concrete example can be like the diagram below:

          end entity                                                                     CA
             |                                                                            |
             |                         /ndn/edu/ucla/_NEW/...                             |
             | -------------------------------------------------------------------------> |
             |  JSON{"Request-ID":"001", "Instruction":"Provide your email address",...}  |
             | <------------------------------------------------------------------------- |
             |                                                                            |
             |  .../_POLL/{"Reuqest-ID":"111"}/EMAIL/{"Address":"zhiyi@cs.ucla.edu"}}/... |
             | -------------------------------------------------------------------------> |
             |                                                                   Call ChallengeEmail to
             |                                                              handle the email address....> Send a Email
             |            JSON{"Instruction":"Please check you email and ..."}            |
             | <------------------------------------------------------------------------- |
             |                                                                            |
             |     .../_POLL/{"Reuqest-ID":"111"}/EMAIL/{"Verification-Code:123"}}/...    |
             | -------------------------------------------------------------------------> |
             |                                                                   Call ChallengeEmail to
             |                                                                    handle the code value
             |   JSON{"Instruction":"Congratulation", "Cert":"/ndn/edu/ucla/CERT/111"}    |
             | <------------------------------------------------------------------------- |
             |                                                                            |
             |                           /ndn/edu/ucla/CERT/111                           |
             | -------------------------------------------------------------------------> |
             |                                Certificate                                 |
             | <------------------------------------------------------------------------- |


### 4.3 PIN Challenge Example

The core idea in PIN Challenge Module (ChallengePIN) is to ask end entity and authority to
communicate directly.  A very secure way is to have two parties meet physically to get PIN
code.

The main process will be explained with a concrete example: user wants assign a certificate for his phone from his laptop.

- Before Challenge Setup

  If a CA would like to provide ChallengePIN as a available challenge.  Once CA receives a
  NEW interest, CA should add the PIN Challenge item to the challenge list.
  As mentioned in section 2.2.2, there are two JSON field `Challenge-Type` and `Challenge-Instruction` for each challenge item.
  Challenge Module should provide these two information.

  For example, CA `/zhiyi/laptop` receives a NEW interest `/zhiyi/laptop/_NEW/[Self-signed Cert]`. CA then return a JSON file which includes a challenge item like:

       "Challenge-Type": "PIN"
       "Challenge-Instruction": "Just leave the input bar empty."

- Challenge Setup

  Once end entity send an Interest packet indicating ChallengePIN is selected as the
  verification method, CA will let ChallengePIN to handle the `ChallengeInfo` component.
  ChallengePIN will get the an empty component from POLL interest and generate a random PIN code and express it to CA.
  Also this PIN code will be stored by CA.

  In the example, user sends a interest `/zhiyi/laptop/_POLL/{"Reuqest-ID":"111"}/PIN//[signature parts]`.
  ChallengePIN would generate a PIN code like 123 and express it to CA.
  In the replying data, the JSON file contains a part like:

       "Challenge-Instruction": "Please figure out PIN code from CA".

- Challenge Verification

  End entity should figure out an approach to obtain the PIN.  The verification will be done
  once end entity sends the PIN to CA in the POLL interest.  On CA side, CA
  will express the challenge value to ChallengePIN. ChallengePIN will check the value and finish challenge.

  In our example, user directly input the code to his phone after he gets the code from laptop.
  Then he provide the number to CA in the following interest `/zhiyi/laptop/_POLL/{"Reuqest-ID":"111"}/PIN/{"PIN-Code":"123"}/[signature parts]`.
  CA will express 123 to ChallengePIN.
  In the answering JSON file, it contains:

      "Challenge-Instruction": "Challenge is done."
      "Certificate-Path": "/zhiyi/laptop/CERT/111"

An concrete example can be like the diagram below:

          end entity                                                                     CA
             |                                                                            |
             |                              /zhiyi/laptop/_NEW/...                        |
             | -------------------------------------------------------------------------> |
             |         JSON{"Reuqest-ID":"111", "Instruction":"Leave empty",...}          |
             | <------------------------------------------------------------------------- |
             |                                                                            |
             |                    /zhiyi/laptop/{"Reuqest-ID":"111"}/PIN//...             |
             | -------------------------------------------------------------------------> |
             |                                                                   Call ChallengePIN to
             |                                                                    generate PIN code
             |             JSON{"Instruction":"Please figure out the PIN",..}             |
             | <------------------------------------------------------------------------- |
             |                                                                            |
             |     /zhiyi/laptop/_POLL/{"Reuqest-ID":"111"}/PIN/{"PIN-Code":"123"}/...    |
             | -------------------------------------------------------------------------> |
             |                                                                  Call ChallengePIN to
             |                                                                   handle the PIN code
             |     JSON{"Instruction":"Congratulation", "Cert":"/zhiyi/laptop/CERT/001"}  |
             | <------------------------------------------------------------------------- |
             |                                                                            |
             |                            /zhiyi/laptop/CERT/111                          |
             | -------------------------------------------------------------------------> |
             |                                  Certificate                               |
             | <------------------------------------------------------------------------- |
