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
* For CAs not running on local node, ndncert should be able to answer the list and/or probe

Therefore we need to use a new kind of CA item in the configuration to support new features:
```
{
  "ca-list":
    {
        "resolver-ca-prefix": "/ndn",
        "probe": "example",
        "ca-info": "example",
        "signer-cert": "/ndn/edu/ucla/cs/zhiyi/KEY/%9A%E0%C6%C6%09%7C%92i/self/%FD%00%00%01Z%B0%2AJ%B4",
        "related-ca-list":
        [
          {
            "ca-prefix": "/ndn/edu/arizona",
            "ca-info": "example",
            "probe": "example",
            "certificate": "Bv0CJAcsCANuZG4IBXNpdGUxCANLRVkICBG8IvRjFf8XCARzZWxmCAn9AAABWcgU2aUUCRgBAhkEADbugBX9AU8wggFLMIIBAwYHKoZIzj0CATCB9wIBATAsBgcqhkjOPQEBAiEA/////wAAAAEAAAAAAAAAAAAAAAD///////////////8wWwQg/////wAAAAEAAAAAAAAAAAAAAAD///////////////wEIFrGNdiqOpPns+u9VXaYhrxlHQawzFOw9jvOPD4n0mBLAxUAxJ02CIbnBJNqZnjhE50mt4GffpAEQQRrF9Hy4SxCR/i85uVjpEDydwN9gS3rM6D0oTlF2JjClk/jQuL+Gn+bjufrSnwPnhYrzjNXazFezsu2QGg3v1H1AiEA/////wAAAAD//////////7zm+q2nF56E87nKwvxjJVECAQEDQgAES9Cb9iANUNYmwt5bjwNW1mZgjzIkDJb6FTCdiYWnkMMIVxh2YDllphoWDEAPS6kqJczzCuhnGYpZCp9tTaYKGxZMGwEDHB0HGwgDbmRuCAVzaXRlMQgDS0VZCAgRvCL0YxX/F/0A/Sb9AP4PMTk3MDAxMDFUMDAwMDAw/QD/DzIwMzcwMTE3VDIxMjg0NhdIMEYCIQDXkR1hF3GiP7yLXq+0JBJfi9QC+hhAu/1Bykx+MWz6RAIhANwelBTxxZr2C5bD15mjfhWudK4I1tOb4b/9xWCHyM7F",
            "supported-challenges":
            [
              { "type": "PIN" },
              { "type": "Credential"}
            ]
          },
          {
            "ca-prefix": "/ndn/edu/memphis",
            "ca-info": "example",
            "probe": "example",
            "certificate": "Bv0CJAcsCANuZG4IBXNpdGUxCANLRVkICBG8IvRjFf8XCARzZWxmCAn9AAABWcgU2aUUCRgBAhkEADbugBX9AU8wggFLMIIBAwYHKoZIzj0CATCB9wIBATAsBgcqhkjOPQEBAiEA/////wAAAAEAAAAAAAAAAAAAAAD///////////////8wWwQg/////wAAAAEAAAAAAAAAAAAAAAD///////////////wEIFrGNdiqOpPns+u9VXaYhrxlHQawzFOw9jvOPD4n0mBLAxUAxJ02CIbnBJNqZnjhE50mt4GffpAEQQRrF9Hy4SxCR/i85uVjpEDydwN9gS3rM6D0oTlF2JjClk/jQuL+Gn+bjufrSnwPnhYrzjNXazFezsu2QGg3v1H1AiEA/////wAAAAD//////////7zm+q2nF56E87nKwvxjJVECAQEDQgAES9Cb9iANUNYmwt5bjwNW1mZgjzIkDJb6FTCdiYWnkMMIVxh2YDllphoWDEAPS6kqJczzCuhnGYpZCp9tTaYKGxZMGwEDHB0HGwgDbmRuCAVzaXRlMQgDS0VZCAgRvCL0YxX/F/0A/Sb9AP4PMTk3MDAxMDFUMDAwMDAw/QD/DzIwMzcwMTE3VDIxMjg0NhdIMEYCIQDXkR1hF3GiP7yLXq+0JBJfi9QC+hhAu/1Bykx+MWz6RAIhANwelBTxxZr2C5bD15mjfhWudK4I1tOb4b/9xWCHyM7F",
            "supported-challenges":
            [
              { "type": "PIN" }
            ]
          }
        ]
    },
  ...
}
```