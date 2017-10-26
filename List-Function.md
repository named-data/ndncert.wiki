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
* CA should be able to support not only `/localhost/CA/LIST` but also allow other nodes to send LIST interest, e.g., `/ndn/CA/LIST`.
* CA should be able to work as a proxy for other CAs and redirect certificate request to other CAs
* For CAs not running on local node, ndncert should be able to control 

Therefore we need to use new CA configuration format to support new features:
```
{
  "list-function-alias": # CA will answer those interests all local available CAs and trusted CAs
  [
    { "prefix": "/localhost/CA/LIST"},
    { "prefix": "/ndn/CA/LIST" }
  ],
  "trusted-ca-list": # CAs that are trusted, not including local CAs. CA will fetch trusted CA config
  [
    { "ca-name": "/ndn/edu/arizona/CA"},
    { "ca-name": "/ndn/edu/memphis/CA"}
  ],
  "local-ca-list":
  [
    {
        "ca-prefix": "/ndn/edu/ucla/cs/zhiyi",
        # if there is no "ca-info", the signer of the CA anchor will be showed
        # if there is no "probe", the probe will be disabled
        "issuing-freshness": "720",
        "validity-period": "360",
        "ca-anchor": "/ndn/edu/ucla/cs/zhiyi/KEY/%9A%E0%C6%C6%09%7C%92i/self/%FD%00%00%01Z%B0%2AJ%B4",
        "supported-challenges":
        [
            { "type": "PIN" }
        ]
    },
    {
        "ca-prefix": "/ndn/site1",
        "ca-info": "CA for ndn site1",
        "probe": "Please use your email address as probe info",
        "issuing-freshness": "720",
        "validity-period": "360",
        "ca-anchor": "/ndn/site1/KEY/%11%BC%22%F4c%15%FF%17/self/%FD%00%00%01Y%C8%14%D9%A5",
        "supported-challenges":
        [
            { "type": "PIN" },
            { "type": "Email"}
        ]
    }
  ]
}
```

