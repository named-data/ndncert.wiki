CA Configuration Sample
=======================

```
{
  "ca-list":
  [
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
    {
        "ca-prefix": "/ndn/edu/ucla/cs/zhiyi",
        "issuing-freshness": "720",
        "validity-period": "360",
        "supported-challenges":
        [
            { "type": "PIN" }
        ]
    },
    {
        "ca-prefix": "/ndn/site1",
        "probe": "input email address",
        "issuing-freshness": "720",
        "validity-period": "360",
        "supported-challenges":
        [
            { "type": "PIN" }
        ]
    }
  ]
}
```