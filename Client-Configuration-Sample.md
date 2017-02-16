Client configuration, which contains a set of Certificate Authority (CA) information, is designed to be used by requester when starts a new request.
From requester's prespective, client configuration would provide a CA list;
once requester chooses one CA to request a certificate, configuration would guide requester how to do next step.

Client configuration contains a list of CA information; for each CA entry, it contains:

  * ca-prefix: CA name prefix
  * ca-info: A readable name with a brief introduction of CA
  * probe: Whether CA requires a _PROBE for name assignment ahead of certificate request. If need, this field would contian a readable instruction what should be used as a _PROBE parameter; for example, an email address or a employee ID would be a possible _PROBE parameter.
  * supported-challenge: A list of supported challenge types

A client configuration sample can be:

        {
          "ca-list":
          [
              {
                  "ca-prefix": "/ndn/edu/ucla/CA",
                  "ca-info": "UCLA's ceritificate authority, located in BH4805.",
                  "probe": "Please use your email address to apply a namespace first. UCLA email is preferred.",
                  "supported-challenges":
                  [
                      { "type": "PIN" },
                      { "type": "EMAIL" }
                  ]
              },
              {
                  "ca-prefix": "/ndn/edu/ucla/zhiyi/CA",
                  "ca-info": "Zhiyi's own ceritificate authority",
                  "supported-challenges":
                  [
                      { "type": "PIN" }
                  ]
              }
          ]
        }
