NDNCERT CA Manual
=================

This manual shows how to setup certificate authority using NDNCERT.
We take a personal CA as an example.

Contents:
* Prerequisites
* Setup the CA
* Publish issued certificate to NDN Repo
* Add email as an out-of-band identity challenge
* Checking status of your running CAs
* Multiple CAs running on same device

Prerequisites
-------------
* Your personal certificate /example/KEY/xxxxx/xxx/xxx
* If you want CA to publish certificate to local repo, have repo-ng running with TCP bulk insertion enabled
* If you want to use email as out-of-band identity challenge, have SMTP service running (which could either be running locally or remotely, e.g., [Sparkpost](https://www.sparkpost.com) or other equivalent services)

Setup NDN Testbed CA
---------------------
Open ndncert NDN CA config file and edit it as:
```
// ndn.ca.conf
{
  "ca-list":
  [
    {
        "ca-prefix": "/prefix",
        "issuing-freshness": "720",
        "validity-period": "360",
        "ca-info": "My Personal CA",
        "supported-challenges":
        [
            { "type": "PIN" }
        ]
    }
  ]
}
```

Then run ndn testbed CA by the following command in terminal:

```
ndncert-ca-server -c ndn.ca.conf
```

This will start a NDNCERT daemon.
The CA verifies a requestor by PIN code and issues certificates under the prefix `/prefix`.
The maximum validity period that allowed is `360` days.


Publish issued certificate to repo-ng
-------------------------------------
If repo-ng is already running, you can run NDNCERT CA with options `-r`.

```
ndncert-ca-server -f ucla.ca.conf -r
```

In this way, NDNCERT CA will publish all issued certificate to repo-ng using the default TCP socket `localhost:7376`.
If the running repo-ng is not using default socket, you can specify the host and port with option `-H` and `-P`.

```
ndncert-ca-server -f ucla.ca.conf -r -H yourhost -P yourport
```

Add email as an out-of-band identity challenge
----------------------------------------------

To add email as a out-of-band challenge, edit the `supported-challenges` field in your ca conf. Take UCLA ca as an example:

```
// ucla.ca.conf
{
  "ca-list":
  [
    {
        "ca-prefix": "/prefix",
        "issuing-freshness": "720",
        "validity-period": "360",
        "ca-info": "My Personal CA",
        "supported-challenges":
        [
            { "type": "PIN" },
            { "type": "Email" }
        ]
    }
  ]
}
```

Then you need to edit `ndncert-mail.conf`.
Please see [[Deploy Email Challenge]] for more details.

Checking status of your running CAs
-----------------------------------
To check the current status of your running CA, use the command 'ndncert-ca-status'. An example is shown as follows.

```
-> ndncert-ca-status
Request ID: 7606930243737969087	Current Status: need-code
Applying CA: /ndn
Applying for key: /ndn/Arizona/KEY/%8E%28%93%DA%99%7C%F0%E1
Challenge Secret: {
    "code-timepoint": "20180202T011527.670291",
    "code": "880713",
    "attempt-times": "3"
}
```

As shown, there is a pending request applying for key `/ndn/Arizona/KEY/%8E%28%93%DA%99%7C%F0%E1`. The secret code for the request is `880713`.
CA operator should only give out the number to the requester if you trust the requester.

Multiple CAs running on same device
-----------------------------------

If you want to run multiple CAs on same device, you can just create multiple CA configs and run NDNCERT CA with different `-c` arguments.