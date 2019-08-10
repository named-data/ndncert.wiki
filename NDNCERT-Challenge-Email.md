# NDNCERT Email Challenge

Email-based Challenge Module (ChallengeEmail) validates claims for the namespace based on email possession verification.
The specific namespace that can be claimed based on the email possession depends on the specific CA module and can be directly inferred from the email or be on the first-claim-first-given basis.

The operations of Email Challenge can be summarized as follows:

- Determining namespace (e.g., using `_PROBE` command) and generating certificate request
- Email challenge selection
- Informing CA about which email will be used for verification
- Obtaining verification code from email
- Challenge confirmation
- Success or failure

An example of the overall process is shown in the following diagram:
```

   requester                                                                   CA
       |                               PROBE STEP                               |
       |                                                                        |
       |   Interest /ndn/edu/ucla/CA/_PROBE/[digest]                            |
       |   Param = {"email":"zhiyi.zhang@ucla.edu"}                             |
       | ---------------------------------------------------------------------> |
       |                                                                        |
       |   Data, Content={"email":"zhiyi.zhang@ucla.edu",                       |
       |                  "name":"/ndn/edu/ucla/zhiyi.zhang"}                   |
       |   Signed by CA                                                         |
       | <--------------------------------------------------------------------- |
       |                                                                        |
       |                                NEW STEP                                |
       |                                                                        |
       |   Interest /ndn/edu/ucla/CA/_NEW/[digest]                              |
       |   Param = {"eddh-pub", CertRequest, Token},                            |
       |   Signed by Requester                                                  |
       | ---------------------------------------------------------------------> |
       |                                                                        |
       |   Data, Content={"eddh-pub", "request-id", "status",                   |
       |                  "challenges" (contain "Email")}                       |
       |   Signed by CA                                                         |
       | <----------------------------------------------------------------------|
       |                                                                        |
       |                             CHALLENGE STEP                             |
       |                                                                        |
       |   Interest /ndn/edu/ucla/CA/_CHALLENGE/[request-id]/[digest]           |
       |   Param = AES{"selected-challenge", "email":"zhiyi.zhang@ucla.edu"},   |
       |   Signed by Requester                                                  |
       | ---------------------------------------------------------------------> |
       |                                                                        |
       |                             Check whether the email is the same as in PROBE
       |                           Generate verification code and email to requester
       |                                                                        |
       |   Data,                                                                |
       |   Content=AES{"status", "challenge-status",                            |
       |               "remaining-tries", "remaining-time"}                     |
       |   Signed by CA                                                         |
       | <--------------------------------------------------------------------- |
       |                                                                        |
       ~                                                                        |
Discover verification code                                                      |
(by checking email)                                                             |
       ~                                                                        |
       |                                                                        |
       |   Interest /ndn/edu/ucla/CA/_CHALLENGE/[request-id]/[digest]           |
       |   Param = AES{"code"}                                                  |
       |   Signed by Requester                                                  |
       | ---------------------------------------------------------------------> |
       |                                                                        |
       |                                                                        |
       |   Data                                                                 |
       |   Content={"request-id":"111", "status": "pending",                    |
       |            "challenge": "EMAIL"}                                       |
       |   Signed by CA                                                         |
       | <--------------------------------------------------------------------- |
       |                                                                        |
```

1. (Pre-knowledge) The requester build up the trust to CA (installed the CA's certificate).

2. (Pre-knowledge) The requester determines from which CA certificate should be requested.

```
/ndn/edu/ucla/CA
```

3. (Pre-knowledge) The requester knows whether the CA requires PROBE step.

4. If CA type requires/provides `_PROBE` capabilities, determine the available/allowed namespace for the sub-identity, e.g., `/ndn/edu/ucla/cs/zhiyi`.

5. Generate a key-pair and the certificate request.

```
/ndn/edu/ucla/cs/zhiyi/KEY/%01/cert-request/%00
```

6. Send `_NEW` command to the CA.

```
/ndn/edu/ucla/CA/_NEW
```

7. Validate the signature of reply data. Get the request ID and available challenge list from data.

8. Send `_CHALLENGE` command, selecting `EMAIL` as a challenge and providing requester's email.

```
/ndn/edu/ucla/CA/_CHALLENGE/[Request-id]
```

9. Validate the signature of reply data.

10. (Out-of-band) Obtain verification code by checking email.

11. Send `_CHALLENGE` command, confirming the verification code.

```
/ndn/edu/ucla/CA/_CHALLENGE/[Request-id]
```

12. Validate the signature of reply data. If response to `_CHALLENGE` is success, the requester can download the certificate using `_DOWNLOAD`.
If response is pending, periodically send `_CHALLENGE` requests to update the status.