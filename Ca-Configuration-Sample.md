CA Configuration Sample
=======================

```
{
  "list-function-aliases": # CA will answer those interests all local available CAs and trusted CAs
  [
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
        "ca-prefix": "/ndn/edu/ucla/cs/zhiyi/CA",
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
        "ca-prefix": "/ndn/site1/CA",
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
