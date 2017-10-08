NDNCERT Renewal Protocol
========================

Certificate renewal is to renewal a certificate ID without changing the namespace of the certificate.

Protocol Overview
=================
```
       certificate requester                        CA
                 |                                   |
        Generate key pair                            |
  Generate certificate request                       |
                 |                                   |
                 |              _RENEW               |
                 | --------------------------------> |
                 |                                   |
                 |                Store request instance and Generate request ID
                 |                  Collect all available challenges
                 |                                   |
                 |               Data                |
                 | <-------------------------------- |
                 |                                   |
```
**The following steps are the same as the NDNCERT protocol for new certificate application.**

Protocol Detail
===============

## _RENEW Command Interest

**The only difference between _NEW and _RENEW is the signature of the interest packet**

- Interest parameters
  * Command Type `_RENEW`
  * User certificate request
  * a signature signed by old certificate private key: For certificate renewal when user wants
    to change key pair.

- MustBeFresh field must be set

- Interest Signature
  * Signature must be signed by `user certificate key`

- Verification

  When received, several parts need to be verified to ensure authentication:
  * certificate request signature must be verified by the public key provided in the **new certificate request**
  * command interest signature must be verified by public key of the **old certificate** for that namespace
    * Valid signature
    * The signature key matches the certificate name
    * The old certificate still not expires

- Interest naming convention

  The interest name format for new certificate and certificate renewal is as follow
  ```
  /CA-prefix/_RENEW/<new-certificate-request-with-old-namespace>/[signature by old private key]
            \     /\                                           /
             --  -  ---------  --------------------------------
               \/            \/
           Command Type  Certificate component
  ```

## Data packet answering _RENEW

**Totally same as the data packet answering the _NEW interest**

- JSON format
  * status: The application status.
  * request-id: The unique ID of the request
  * challenges: A challenge list from which the certificate requester can select one to go to next step
  * challenge
    * challenge-type: The identifier of the challenge

- Example of JSON

  The example is as follow:

        Example #1
        {
          "status": "pending",
          "request-id": "1209381203",
          "challenges": [
            {
              "challenge-type": "PIN"
            },
            {
              "challenge-type": "Email"
            }
          ]
        }
