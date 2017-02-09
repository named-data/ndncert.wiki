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
             |      Interest for /zhiyi/CA/{"request-id":"111"}/PIN/{}/<signature>        |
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
             |                     "cert": "/zhiyi/CA/DOWNLOAD/{"request-id":"111"}"      |
             |            Signed by CA                                                    |
             | <------------------------------------------------------------------------- |
             |                                                                            |
             ~                                                                            ~
             ~                                                                            ~
             |                R E T R I E V I N G   C E R T I F I C A T E                 |
             |                                                                            |
             |           Interest for /zhiyi/CA/DOWNLOAD/{"request-id":"111"}             |
             | -------------------------------------------------------------------------> |
             |                                                                            |
             |       Data, Content=Certificate(/zhiyi/subnamespace/KEY/%01/my/%FD01)      |
             | <------------------------------------------------------------------------- |
