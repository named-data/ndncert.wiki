NDNCERT CA Configuration
========================

A CA configuration is for a name owner to manage its NDNCERT-based Certificate Authority (CA).
Such configuration is a JSON format file.
To be more specific, it has a format as follow (each `[description]` represent a value that the user should fulfill).

```
{
  "ca-prefix": "[CA NDN name]",
  "issuing-freshness": "[a number in unit of second]",
  "validity-period": "[a number in unit of day]",
  "ca-info": "[a brief description of the CA]",
  "probe": "[JSON attribute]:[JSON attribute]:[...]"
  "supported-challenges":
  [
    { "type": "[Challenge ID]" },
    { "type": "[Challenge ID]" }
  ]
  "name-assignment":
  {
    "[type]": "[format-option]"
  }
}
```

Details of each JSON attribute is as follow.
  * (**required**) ca-prefix: CA name prefix
  * (**required**) issuing-freshness: The freshness of newly issued certificate Data packet
  * (**required**) validity-period: The **MAXIMUM** validity period of newly issued certificate Data packet
  * (**optional**) ca-info: A readable brief introduction of the CA
  * (**optional**) probe: If a user wants to enforce the PROBE (name assignment process), the user needs to set this value to be a list of JSON attributes in the format of `[JSON attribute]:[JSON attribute]:...:[JSON attribute]`. As an example, if the CA requires the PROBE Interest carries requester's email and full name, the probe should be `email:full-name`.
  * (**required**) supported-challenges: A list of challenges that are supported by the CA
  * (**optional**) name-assignment: A list of name assignment functions that are used by the CA. The available assignment function types supported are `param`, `hash`, `random`. Param and hash takes NDN-name like formatting, replacing probe parameter key to values. Random is 
simply a random assignment function.

A CA configuration example:
```
{
  "ca-prefix": "/example",
  "issuing-freshness": "720",
  "validity-period": "360",
  "ca-info": "An example NDNCERT CA",
  "probe": "email:name"
  "supported-challenges":
  [
    { "type": "PIN" },
    { "type": "Email" }
  ]
  "name-assignment":
  {
    "param": "/name/email"
    "hash": "/email"
    "random": "doesNotMatter"
  }
}
```