Two simple steps and Get your NDN Identity and Become a namespace owner
=======================================================================

Prerequisite
------------
* Installed the NDNCERT library and Command line tools
* Installed the NDN Forwarding Daemon (NFD)


Step 1: Get an NDN certificate
------------------------------
In your terminal, run
```
ndncert-client
```
Then the command will show all the available namespaces that you can obtain a certificate.
If this is the first time you run the tool, there supposed to be one item listed there:
```
Index         CA Namespace 	 CA Intro            CA Introduction
  0	       /ndn/CA	       NDN Testbed CA      No requirement
```
Then type in the index number, which is `0` here.
After that, follow the instruction on the output and you can get a certificate issued from NDN testbed CA.

Step 2: Become a CA on your own namespace
-----------------------------------------
Want to become a CA for the namespace you just obtained? 
You just need to edit the NDNCERT configuration file.


Suppose you just got a certificate for identity `/ndn/edu/ucla/zhiyi`, use the following text to replace the sample configuration in your configuration file `ca.conf`.
```
{
  "ca-list":
  [
    {
        "ca-prefix": "/ndn/edu/ucla/zhiyi",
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
Then simply by running the following command line tool, you become a CA for the namespace `/ndn/edu/ucla/zhiyi`
```
ndncert-ca-server
```

