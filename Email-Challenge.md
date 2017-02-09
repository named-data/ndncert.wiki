The core idea in Email-based Challenge Module (ChallengeEmail) is to verify end entity's possession of a valid Email Address.

Use case for the challenge: management of certificates for big namespace. For example, creating a certificate from a ndn testbed certificate authority `/ndn/CA`.

The operations of PIN Challenge can be summarized as follows:

- Challenge selection
- Noticing certificate authority email address
- Obtaining verification code from email
- Challenge confirmation
- Success or failure

An example of the overall process is shown in the following diagram:

         requester                                                                       CA
             |                                                                            |
             |              Interest for /ndn/CA/_NEW/<cert>/<signature>                  |
             | -------------------------------------------------------------------------> |
             |                                                                            |
             |  Data, Content={"request-id":"111", "status": "need-email"}, Signed by CA  |
             | <------------------------------------------------------------------------- |
             |                                                                            |
      Validate CA signature.                                                              |
      Immediately abort if signature cannot be validated                                  |
             |                                                                            |
             |                 I N I T I A T I N G   C H A L L E N G E                    |
             |                                                                            |
             |            Interest for /ndn/CA/_USE/{"request-id":"111"}/EMAIL/           |
             |                 {"email":"zhiyi@cs.ucla.edu"}/<signature>                  |
             | -------------------------------------------------------------------------> |
             |                                                                            |
             |                                                        Validate signature using corresponding certificate
             |                                                        Immediately abort if signature cannot be validated
             |                                                                            |
             |                                                        Generate verification code and email to requester
             |                                                                            |
             |      Data, Content={"request-id":"111", "status": "need-challenge"},       |
             |            Signed by CA                                                    |
             | <------------------------------------------------------------------------- |
             |                                                                            |
      Validate CA signature.                                                              |
      Immediately abort if signature cannot be validated                                  |
             |                                                                            |
             ~                                                                            |
      Discover verification code                                                          |
      (by checking email)                                                                 |
             ~                                                                            |
             |                                                                            |
             |                  F I N I S H I N G   C H A L L E N G E                     |
             |                                                                            |
             |     /ndn/CA/_POLL/{"request-id":"111"}/EMAIL/{"code":"123"}/<signature>    |
             | -------------------------------------------------------------------------> |
             |                                                                            |
             |                                                        Validate signature using corresponding certificate
             |                                                        Immediately abort if signature cannot be validated
             |                                                                            |
             |      Data, Content={"request-id":"111", "status": "finished",              |
             |                     "cert": "/ndn/CA/_DOWNLOAD/{"request-id":"111"}"       |
             |            Signed by CA                                                    |
             | <------------------------------------------------------------------------- |
             |                                                                            |
      Validate CA signature.                                                              |
      Immediately abort if signature cannot be validated                                  |
             |                                                                            |
             ~                                                                            ~
             ~                                                                            ~
             |                R E T R I E V I N G   C E R T I F I C A T E                 |
             |                                                                            |
             |             Interest for /ndn/CA/_DOWNLOAD/{"request-id":"111"}            |
             | -------------------------------------------------------------------------> |
             |                                                                            |
             |     Data, Content=Certificate(/ndn/zhiyi/subnamespace/KEY/%01/my/%FD01)    |
             | <------------------------------------------------------------------------- |

1. (Pre-knowledge) The requester build up the trust to CA (installed the CA's certificate).

2. (Pre-knowledge) The requester determines from which CA certificate should be requested.

        /ndn/CA

3. (Pre-knowledge) The requester determines which type of CA (= how namespace is managed).

4. If CA type requires/provides `_PROBE` capabilities, determine the available/allowed namespace for the sub-identity, e.g., `/ndn/zhiyi`.

5. Generate a key-pair and the certificate request.

        /ndn/zhiyi/KEY/%01/cert-request/%00

6. Send `_NEW` command to the CA.

        /ndn/CA/_NEW/<cert>/<signature>

7. Validate the signature of reply data. Get the request ID and available challenge list from data.

8. Send `_USE` command, selecting `EMAIL` as a challenge and providing requester's email.

        /ndn/CA/_USE/{"request-id":"111"}/EMAIL/{"email":"zhiyi@cs.ucla.edu"}/<signature>

9. Validate the signature of reply data.

10. (Out-of-band) Obtain verification code by checking email.

11. Send `_POLL` command, confirming the verification code.

        /zhiyi/CA/_POLL/{"request-id":"111"}/EMAIL/{"code":"123"}/<signature>

12. Validate the signature of reply data. If response to `_POLL` is an issued certificate ("status": "success"), download it using the provided link to encapsulated cert (or a key bundle).

If response is ("status": "pending"), periodically send `_POLL` requests.

        /zhiyi/CA/_POLL/{"request-id":"111"}/_STATUS/<signature>