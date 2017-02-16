Client configuration, which contains a set of Certificate Authority (CA) information, is designed to be used by requester when starts a new request.
From requester's prespective, client configuration would provide a CA list;
once requester chooses one CA to request a certificate, configuration would guide requester how to do next step.

Client configuration contains a list of CA information; for each CA entry, it contains:

  * ca-prefix: CA name prefix
  * ca-info: A readable name with a brief introduction of CA
  * need-probe: Whether CA requires a _PROBE for name assignment ahead of certificate request
  * probe-instruction: If need-probe is true, this field would contian a readable instruction what should be used as a _PROBE parameter; for example, an email address or a employee ID would be a possible _PROBE parameter.
  * supported-challenge: A list of supported challenge types

A client configuration sample can be:

        {
          "ca-prefix": "/ndn/edu/ucla"
          "ca-info": "UCLA's ceritificate authority, located in BH4805"
          "need-probe": "true"
          "probe-instruction": "Please use your email address to apply a namespace first. UCLA email is preferred."
          "supported-challenge":[
            {
              "challenge-type":"EMAIL"
            }
          ]
        }
        {
          "ca-prefix": "/ndn/edu/ucla/zhiyi"
          "ca-info": "Zhiyi's own ceritificate authority"
          "need-probe": "false"
          "supported-challenge":[
            {
              "challenge-type":"PIN"
            }
            {
              "challenge-type":"EMAIL"
            }
          ]
        }
