NDNCERT LIST Funciton
=====================

NDNCERT list function aims to enable requesters send LIST interest to get all available CA information

Intra-node LIST Function
------------------------
```
           certificate requester                        CA
                     |        /localhost/CA/LIST         |
                     | --------------------------------> |
                     |                                   |
                     |                                   |
                     |           All available CAs       |
                     | <-------------------------------- |
                     |                                   |
              Select one CA                              |
                     |        _PROBE (app name)          |
                     | --------------------------------> |
                     |                                   |
                     |                        Assign an available namespace
                     |               Data                |
                     | <-------------------------------- |
                     |                                   |
            Generate key pair                            |
      Generate certificate request                       |
                     |                                   |
                     |               _NEW                |
                     | --------------------------------> |
                     |                                   |
                     |                      Store request instance and Generate request ID
                     |                Generate a PIN code and appears on the window of NDNCERT CA
                     |                                   |
                     |               Data                |
                     | <-------------------------------- |
                     |                                   |
    Requester types in the code from app                 |
                     |                                   |
                     |   _SELECT (with encrypted code)   |
                     | --------------------------------> |
                     |                                   |
                     |                        Code is right, issue cert
                     |                            if wrong, abort
                     |             _DOWNLOAD             |
                     | --------------------------------> |
                     |                Data               |
                     | <-------------------------------- |
```
The interest packet name is fixed for now:
```
Interest: /localhost/CA/LIST
```

CA registers the prefix  `/localhost/CA/LIST` when starts. Whenever CA receives the interest packet. CA would collect all the available CAs and generate a json in NDNCERT client configuration format and reply.

The data packet is signed by the CA using the **default key of the local KeyChain**.
The json format of the data packet is the same as the client configuration, which is like:
```
{
  "ca-list":
  [
       {
           "ca-prefix": "/ndn/edu/ucla/CA",
           "ca-info": "UCLA's certificate authority, located in BH4805.",
           "probe": "Please use your email address to apply a namespace first. UCLA email is preferred.",
           "supported-challenges":
           [
               { "type": "PIN" },
               { "type": "EMAIL" }
           ]
       },
       {
           "ca-prefix": "/ndn/edu/ucla/zhiyi/CA",
           "ca-info": "Zhiyi's own certificate authority",
           "supported-challenges":
           [
               { "type": "PIN" }
           ]
       }
  ]s
}
```

Inter-node LIST Function
------------------------
Two more requirements:
* CA should be able to work as a proxy for other CAs and redirect certificate request to other CAs
* For CAs not running on local node, ndncert should be able to answer the list and/or probe

Therefore we need to use a new kind of CA item in the configuration to support new features:
```
{
    "resolver-ca-prefix": "/ndn",
    "issuing-freshness": "720",
    "validity-period": "360",
    "probe": "Use your email address (edu preferred) as input",
    "ca-info": "NDN Testbed CA",
    "related-ca-list":
    [
      { "ca-prefix": "/ndn/edu/arizona" },
      { "ca-prefix": "/ndn/edu/memphis" }
    ]
    "supported-challenges":
    [
        { "type": "PIN" }
    ]
},
```
Whenever the NDNCERT agent receives a request `/ndn/CA/_LIST`, the agent will answer the interest by collecting all the information a requester needed.
The reply Data packets carry a complete client configuration containing all related CA items.
The format is like:
```
{
  ca-list:
  [
    { "ca-prefix": "/ndn/edu/arizona" },
    { "ca-prefix": "/ndn/edu/memphis" }
  ]
  trust-schema: "/ndn/CA/name/of/trustschema"
}
```