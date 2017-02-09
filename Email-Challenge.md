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
