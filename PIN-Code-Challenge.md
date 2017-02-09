PIN Challenge assumes the certificate requester and certificate authority can agree on a generated PIN in some out-of-band method.  This document doesn't define any specific method how this agreement can be reached.

Use case for the challenge: management of sub-namespace certificate.  For example, creating a certificate for `/zhiyi/iphone` namespace using `/zhiyi` identity's certificate as a local trust anchor / certificate authority.

The operations of PIN Challenge can be summarized as follows:

- Challenge selection
- Reaching agreement out-of-band on PIN code
- Challenge confirmation
- Success of failure

An example of the overall process is shown in the following diagram:

          Requester                                                                      CA
             |                                                                            |
             |             Interest for /zhiyi/CA/_NEW/<cert>/<signature>                 |
             | -------------------------------------------------------------------------> |
             |                                                                            |
             | Data, Content={"request-id":"111", "status": "need-verify"}, Signed by CA  |
             | <------------------------------------------------------------------------- |
             |                                                                            |
      Validate CA signature.                                                              |
      Immediately abort if signature cannot be validated                                  |
             |                                                                            |
             |                 I N I T I A T I N G   C H A L L E N G E                    |
             |                                                                            |
             |     Interest for /zhiyi/CA/{"request-id":"111"}/_USE/PIN/<signature>       |
             | -------------------------------------------------------------------------> |
             |                                                                            |
             |                                                                   Generate PIN and record
             |                                                                      it internally
             |                                                                            |
             |      Data, Content={"request-id":"111", "status": "need-challenge"},       |
             |            Signed by CA                                                    |
             | <------------------------------------------------------------------------- |
             |                                                                            |
      Validate CA signature.                                                              |
      Immediately abort if signature cannot be validated                                  |
             |                                                                            |
             ~                                                                            |
      Discover PIN                                                                        |
      (out-of-band, mechanism currently undefined)                                        |
             ~                                                                            |
             |                                                                            |
             |                  F I N I S H I N G   C H A L L E N G E                     |
             |                                                                            |
             |     /zhiyi/CA/_POLL/{"request-id":"111"}/PIN/{"code":"123"}/<signature>    |
             | -------------------------------------------------------------------------> |
             |                                                                            |
             |      Data, Content={"request-id":"111", "status": "finished",              |
             |                     "cert": "/zhiyi/CA/_DOWNLOAD/{"request-id":"111"}"     |
             |            Signed by CA                                                    |
             | <------------------------------------------------------------------------- |
             |                                                                            |
             ~                                                                            ~
             ~                                                                            ~
             |                R E T R I E V I N G   C E R T I F I C A T E                 |
             |                                                                            |
             |           Interest for /zhiyi/CA/_DOWNLOAD/{"request-id":"111"}            |
             | -------------------------------------------------------------------------> |
             |                                                                            |
             |       Data, Content=Certificate(/zhiyi/subnamespace/KEY/%01/my/%FD01)      |
             | <------------------------------------------------------------------------- |

1. (Pre-knowledge) The requester determines from which CA certificate should be requested

        /zhiyi/CA

2. (Pre-knowledge) The requester determines which type of CA (= how namespace is managed)

3. If CA type requires/provides `_PROBE` capabilities, determine the available/allowed namespace for the sub-identity, e.g., `/zhiyi/iphone` 

4. Generate a key-pair and the certificate request

        /zhiyi/iphone/KEY/%01/cert-request/%00

5. Send `_NEW` command to the CA

        /zhiyi/CA/_NEW/<cert>/<signature>

6. Send `_PROBE` command, selecting `PIN` as a challenge

        /zhiyi/CA/{"request-id":"111"}/_USE/PIN/<signature>

7. (Out-of-band) Reach agreement on PIN

8. Send `_PROBE` command, confirming the PIN

        /zhiyi/CA/_POLL/{"request-id":"111"}/PIN/{"code":"123"}/<signature>

9. If response to `_PROBE` is an issued certificate ("status": "success"), download it using the provided link to encapsulated cert (or a key bundle)

If response is ("status": "pending"), periodically send `_POLL` requests

        /zhiyi/CA/_POLL/{"request-id":"111"}/_STATUS/<signature>
