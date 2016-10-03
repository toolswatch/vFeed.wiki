> Documentation version 0.7.0

> Applied to API 0.7.0 and above (until otherwise noted)

vFeed Framework consists of a python API library to either use as a module, called from your software or directly from command line. In addition to the library, a SQLite database that stores different mapping tables is also provided.

Bear in mind that it is always possible to develop your own API in another language. At the time of this writing, the only official library is written in python. The reasons for this choice are various:

* Numerous security tools are developed in python or can easily import plugins in this language. Therefore, it will be easier to implement the methods that come with vFeed Framework API.
* It is written to be deployed with other pentesting distribution such as Kali, Samurai, NetHunter, FruityWifi etc. In fact, those Linux distribs have all the dependencies needed to make vFeed running without issues.

For more information about the available methods, please refer to [https://github.com/toolswatch/vFeed/wiki/%5B3%5D-Methods-list](vFeed Methods).

With the newest **API 0.6.0**, the code was completely redesigned. It introduces several changes. The `api_calls.py` script highlights how the main methods could be leveraged from your scripts. Otherwise, `vfeedcli.py -h` displays the help. 

In order to ensure a complete compliance with many services and tools that already rely on vFeed.db (The Correlated Community Vulnerability and Threat Database) to extract information, the database structure was not modified.

### vFeed was reported perfectly working on a wide plethora of platforms:

* Unix-based systems with python 2.7.x
* MAC OS X all versions
* Microsoft all versions with portable python 2.7.x
* [Kali Linux](http://www.kali.org/)
* [BackTrack](http://www.backtrack-linux.org)
* [Kali Linux NetHunter](http://www.nethunter.com/)
* [Ubuntu 12.04 LTS](http://www.ubuntu.com/‎)
* [FruityWifi](http://www.fruitywifi.com)
* [The ArchAssault penetration testing distribution] (https://archassault.org/packages/archassault/any/vfeed-git/)
* [PwnPad official ](http://pwnieexpress.com/products/pwnpad) and [Pwnpad Community] (http://www.toolswatch.org/2013/05/installing-my-own-pwnpad-community-for-fun-and-for-less-than-300/)

> Nota: if you have succeeded to make vFeed running without trouble in other OSes than listed above, please let me know at ![](https://vfeed.io/wp-content/uploads/2016/09/support@vfeed.io_.png).

### API Installation

Installing vFeed could be achieved using the following git command:

`git clone https://github.com/toolswatch/vFeed.git`

**or**

By downloading a zipped version of the master repository from this location >> [https://github.com/toolswatch/vFeed/archive/master.zip](https://github.com/toolswatch/vFeed/archive/master.zip)

### vFeed DB Vulnerability and Threat Intelligence Deployment
vFeed DB is an SQLite database that stores the multiple mapping tables with the associated metadata. The database is a mandatory masterpiece of the vFeed framework.

Since August 2016, [vFeed IO] (https://vfeed.io) The New established Provider for Vulnerability and Threat Intelligence is distributing the database resource. 

You may need to [register] (https://vfeed.io/pricing/) with the appropriate Plan in order to download the database. 

### Invoking as API
The `api_calls.py` demonstrates the ability to call a method, which will be querying the data from your own programs/scripts by importing the appropriate library. Let’s see how it operates through some examples.

##### Creating the instance
Before digging into importing the classes, the newest **API v0.6.0** comes with few changes. In fact, the oldest `api.py` has been splitted into 7 classes for the sake of simplicity and code readibility. The new introduced classes are:
* `lib.core.methods.info.py`: Used to render information about CVE alongside other open standards (CWE, CPE, WASC, CAPEC) and Categories such as CERT C++, CWE/SANS Top 25, OWASP Top lists etc.
* `lib.core.methods.ref.py`: Can be leveraged to get information about references and cross-linked sources (IAVM, SCIP..)
* `lib.core.methods.risk.py`: Used to display the CVSS v2 and severity. 
* `lib.core.methods.patches.py`: Mostly used to enumerate hotfixes from 3rd party vendors such as Microsoft, Redhat, Suse etc
* `lib.core.methods.scanners.py` : Leveraged to list information about scanners scripts related to CVEs such as Nessus, OpenVAS .. 
* `lib.core.methods.exploit.py` : Used to list information about exploits PoC related to CVEs such as Metasploit, Exploit-DB .. 
* `lib.core.methods.rules.py` : Can be leveraged to display the IDS/IPS rules to prevent from the attack such as Snort or Suricata 

With every class comes a set of methods. The best way to know about all methods related with a class, apart from the documentation, is to list them using the following command line:

<pre><code>python vfeedcli.py --list
</code></pre>

<pre><code>Methods related to Class:  CveExploit
        |--> get_d2
        |--> get_edb
        |--> get_milw0rm
        |--> get_msf
        |--> get_saint
Methods related to Class:  CveInfo
        |--> get_capec
        |--> get_category
        |--> get_cpe
        |--> get_cve
        |--> get_cwe
        |--> get_wasc
Methods related to Class:  CvePatches
        |--> get_aixapar
        |--> get_cisco
        |--> get_debian
        |--> get_fedora
        |--> get_gentoo
        |--> get_hp
        |--> get_kb
        |--> get_mandriva
        |--> get_ms
        |--> get_redhat
        |--> get_suse
        |--> get_ubuntu
        |--> get_vmware
Methods related to Class:  CveRef
        |--> get_bid
        |--> get_certvn
        |--> get_iavm
        |--> get_osvdb
        |--> get_refs
        |--> get_scip
Methods related to Class:  CveRisk
        |--> get_cvss
        |--> get_severity
        |--> top_alert
Methods related to Class:  CveRules
        |--> get_snort
        |--> get_suricata
Methods related to Class:  CveScanners
        |--> get_nessus
        |--> get_nmap
        |--> get_openvas
        |--> get_oval
Methods related to Class:  ExportJson
        |--> json_dump
</code></pre>

The following code shows how to create a vFeed class instance and retrieve basic information related to a CVE:

<pre><code>from lib.core.methods import CveInfo
cve = "CVE-2014-0160"
info = CveInfo(cve).get_cve()
print info
</code></pre>

The output and since the newest API 0.6.0 is no more a dictionary but a JSON content. The previous `CveInfo(cve).get_cve()` will return the following output:

##### Calling get_cve()
<pre><code>[
    {
        "url": "http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2014-0160", 
        "summary": "The (1) TLS and (2) DTLS implementations in OpenSSL 1.0.1 before 1.0.1g do not properly handle Heartbeat Extension packets, which allows remote attackers to obtain sensitive information from process memory via crafted packets that trigger a buffer over-read, as demonstrated by reading private keys, related to d1_both.c and t1_lib.c, aka the Heartbleed bug.", 
        "id": "CVE-2014-0160", 
        "modified": "2015-03-31T21:59:12.967-04:00", 
        "published": "2014-04-07T18:55:03.893-04:00"
    }
]
</code></pre>

This method returns a JSON content with 5 keys: summary, url, id, published and modified.
In case the CVE is not available yet, you will get this nice warning message:

<pre><code>[!] CVE-2014-0155560 is missed from vFeed Database
[+] Your database is maybe not up-to-date. run `vfeedcli.py --update`
</code></pre>

The `lib.core.methods.info.py` class comes with 6 methods that could be leveraged to dig into CVE information.
* get_capec
* get_category
* get_cpe
* get_cve
* get_cwe
* get_wasc

##### Calling get_cpe()
Similarly we can use the following code to list all the platforms (targets or CPEs) vulnerable to CVE-2014-0160 :

<pre><code>from lib.core.methods import CveInfo
import json
cve = "CVE-2014-0160"
targets = CveInfo(cve).get_cpe()
print targets
print "Total of CPEs found is:", len(json.loads(targets))
</code></pre>

The result is:
<pre><code>[
    {
        "id": "cpe:/a:openssl:openssl:1.0.1:beta2"
    }, 
    {
        "id": "cpe:/a:openssl:openssl:1.0.1a"
    }, 
    {
        "id": "cpe:/a:openssl:openssl:1.0.1"
    }, 
    {
        "id": "cpe:/a:openssl:openssl:1.0.1:beta3"
    }, 
    {
        "id": "cpe:/a:openssl:openssl:1.0.1:beta1"
    }, 
    {
        "id": "cpe:/a:openssl:openssl:1.0.1e"
    }, 
    {
        "id": "cpe:/a:openssl:openssl:1.0.1d"
    }, 
    {
        "id": "cpe:/a:openssl:openssl:1.0.1c"
    }, 
    {
        "id": "cpe:/a:openssl:openssl:1.0.1b"
    }, 
    {
        "id": "cpe:/a:openssl:openssl:1.0.2:beta1"
    }, 
    {
        "id": "cpe:/a:openssl:openssl:1.0.1f"
    }
]
Total of CPEs found is: 11
</code></pre>

Note, that I used `len(json.loads(targets))` to display the total of the CPEs found. It is a good trick for statistics. The total is not included into the JSON content. However, the json library must be imported using `import json`.

##### Calling get_cvss()

Now, let's leverage another class (let's say we want to check about the CVSS and severity). The class to use in this case is `lib.core.methods.risk.py`:

<pre><code>from lib.core.methods import CveRisk
cve = "CVE-2014-0160"
cvss = CveRisk(cve).get_cvss()
print cvss
</code></pre>

<pre><code>[
    {
        "Access Complexity": "low", 
        "Access Vector": "network", 
        "Authentication": "none", 
        "Availability Impact": "none", 
        "Base": "5.0", 
        "Confidentiality Impact": "partial", 
        "Exploit": "10.0", 
        "Impact": "2.9", 
        "Integrity Impact": "none", 
        "Vector": "AV:N/AC:L/Au:N/C:P/I:N/A:N"
    }
]
</code></pre>

This method returns a JSON content with 10 keys : base, impact, exploit, metrics (access vector, access complexity, authentication, confidentiality, integrity and availability impact) and vector.

The CveRisk comes as well with another method `get_severity.py` which adds more information to the CVSS. Here is an example:

<pre><code>from lib.core.methods import CveRisk
cve = "CVE-2008-4250"
severity = CveRisk(cve).get_severity()
print severity
</code></pre>

The JSON output is:
<pre><code>[
    {
        "CVSS v2": [
            {
                "Impact": "10.0", 
                "Access Complexity": "low", 
                "Confidentiality Impact": "complete", 
                "Authentication": "none", 
                "Exploit": "10.0", 
                "Access Vector": "network", 
                "Base": "10.0", 
                "Integrity Impact": "complete", 
                "Availability Impact": "complete", 
                "Vector": "AV:N/AC:L/Au:N/C:C/I:C/A:C"
            }
        ], 
        "Severity": "High", 
        "Top alert": [
            {
                "id": "CWE-691", 
                "title": "Insufficient Control Flow Management"
            }
        ], 
        "Top vulnerable": true
    }
]
</code></pre>

When key _Top vulnerable _is **true**, it means CVSS base, impact and exploit are set to maximum score (value of 10.0).

##### Exporting JSON
First, you have to create a new instance with the appropriate class.

The following code shows how to create a ExportJson() class instance.

<pre><code>from lib.core.methods ExportJson
cve = "CVE-2014-0160"
export = ExportJson(cve).json_dump()
print export
</code></pre>

The JSON content will look like the [following](http://www.toolswatch.org/vfeed/CVE_2014_0160.json)

##### Exporting XML 

Will be updated sooner.

### Command-line based 

vFeed is easily integrated with pentesting labs environment such as Kali, Watobo, Samurai or any OS/device with Python 2.7 such as pwnpad or beaglebone. For this reason, it could be invoked from a command-line. [`vfeedcli.py`] (https://github.com/toolswatch/vFeed/blob/master/vfeedcli.py) is available for this purpose. 

Just run the `python vfeedcli.py -h` in your terminal. A simple help will quickly indicate how to use vFeed.

<pre><code>usage: vfeedcli.py [-h] [-v] [-m method CVE] [-e json_dump CVE]
                   [-s cve|cpe|cwe|oval|text entry] [-u]
                   [--stats get_stats | get_latest] [--list] [--banner]
                   [--migrate]

optional arguments:
  -h, --help            show this help message and exit
  -v                    show program's version number and exit
  -m method CVE, --method method CVE
                        Invoking multiple vFeed built-in functions
  -e json_dump CVE, --export json_dump CVE
                        Export the JSON content
  -s cve|cpe|cwe|oval|text entry, --search cve|cpe|cwe|oval|text entry
                        Search for CVE,CPE,CWE, OVAL or free text
  -u, --update          Update the database
  --stats get_stats | get_latest
                        View the vFeed Database statistics
  --list                Enumerate the list of available built-in functions
  --banner              Print the banner
  --migrate             Migration to MongoDB
</code></pre>

##### Calling get_cve() from command-line

<pre><code> python vfeedcli.py -m get_cve CVE-2013-1347
</code></pre>

For this example, i called the method `get_cve` to verify **CVE-2013-1347** basic information.

The result values should be: 
<pre><code>[
    {
        "url": "http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2013-1347", 
        "summary": "Microsoft Internet Explorer 8 does not properly handle objects in memory, which allows remote attackers to execute arbitrary code by accessing an object that (1) was not properly allocated or (2) is deleted, as exploited in the wild in May 2013.", 
        "id": "CVE-2013-1347", 
        "modified": "2013-12-30T23:22:23.870-05:00", 
        "published": "2013-05-05T07:07:00.527-04:00"
    }
]
</code></pre>

##### Calling get_capec() from command-line
The `get_capec` method has been enriched since the version 0.6.8. In fact, vFeed fully supports and maps with the CAPEC standard requirements. Whenever the data is available, the method returns very nice set of information including methods of attacks and mitigations. Needless to say that vFeed will be expanded to implement the relevant content from CAPEC schema.

Now let's dig into the CAPEC information regarding our beloved CVE-2008-4250 (AKA MS08-067) from the old days.

<pre><code>python vfeedcli.py --method get_capec CVE-2008-4250
</code></pre>
Rock it baby ...
<pre><code>
[
    {
        "attack_method": [
            [
                "Injection"
            ], 
            [
                "API Abuse"
            ], 
            [
                "Modification of Resources"
            ]
        ], 
        "id": "CAPEC-35", 
        "mitigations": [
            [
                "Design: Enforce principle of least privilege"
            ], 
            [
                "Design: Run server interfaces with a non-root account and/or utilize chroot jails or other configuration techniques to constrain privileges even if attacker gains some limited access to commands."
            ], 
            [
                "Implementation: Perform testing such as pen-testing and vulnerability scanning to identify directories, programs, and interfaces that grant direct access to executables."
            ], 
            [
                "Implementation: Implement host integrity monitoring to detect any unwanted altering of configuration files."
            ], 
            [
                "Implementation: Ensure that files that are not required to execute, such as configuration files, are not over-privileged, i.e. not allowed to execute."
            ]
        ], 
        "title": "Leverage Executable Code in Non-Executable Files", 
        "url": "https://capec.mitre.org/data/definitions/CAPEC-35.html"
    }, 
    {
        "attack_method": [
            [
                "Injection"
            ]
        ], 
        "id": "CAPEC-77", 
        "mitigations": [
            [
                "Do not allow override of global variables and do Not Trust Global Variables."
            ], 
            [
                "If the register_globals option is enabled, PHP will create global variables for each GET, POST, and cookie variable included in the HTTP request. This means that a malicious user may be able to set variables unexpectedly. For instance make sure that the server setting for PHP does not expose global variables."
            ], 
            [
                "A software system should be reluctant to trust variables that have been initialized outside of its trust boundary. Ensure adequate checking is performed when relying on input from outside a trust boundary."
            ], 
            [
                "Separate the presentation layer and the business logic layer. Variables at the business logic layer should not be exposed at the presentation layer. This is to prevent computation of business logic from user controlled input data."
            ], 
            [
                "Use encapsulation when declaring your variables. This is to lower the exposure of your variables."
            ], 
            [
                "Assume all input is malicious. Create a white list that defines all valid input to the software system based on the requirements specifications. Input that does not match against the white list should be rejected by the program."
            ]
        ], 
        "title": "Manipulating User-Controlled Variables", 
        "url": "https://capec.mitre.org/data/definitions/CAPEC-77.html"
    }
]
</code></pre>

The `get_capec` method returns 5 keys : id, title, url, attack_method, mitigations.

According to JSON result, we learn that there are 2 CAPEC IDs associated with CVE-2008-4250:
* CAPEC-35
* CAPEC-77

The attack methods used are mainly injection, API abuse and Modification of Resources.
The JSON highlights as well recommended solutions to be implemented to deal with this kind of attack patterns.

You can leverage the `json_dump` export and get the full picture of CVE-2008-4250.

##### Calling get_wasc() from command-line

Support to WASC v2.0 Threat Classification has been introduced with API release 0.6.8 and reflected through a new method `get_wasc`. Whenever the information is available, the method will return ID, title and URL. 
Let's leverage this method to see what it says for CVE-2014-0160

<pre><code>python vfeedcli.py --method get_wasc CVE-2014-0160
</code></pre>

JSON output:
<pre><code>[
    {
        "id": "WASC-7", 
        "title": "Buffer Overflow", 
        "url": "http://projects.webappsec.org/Buffer-Overflow"
    }
]
</code></pre>

##### Calling get_nessus() from command-line

<pre><code>python vfeedcli.py --method get_nessus CVE-2013-1347
</code></pre>

<pre><code>[
    {
        "family": "Windows", 
        "file": "smb_kb2847140.nasl", 
        "id": "66329", 
        "name": "MS KB2847140: Vulnerability in Internet Explorer 8 Could Allow Remote Code Execution (deprecated)"
    }, 
    {
        "family": "Windows : Microsoft Bulletins", 
        "file": "smb_nt_ms13-038.nasl", 
        "id": "66413", 
        "name": "MS13-038: Security Update for Internet Explorer (2847204)"
    }
]
</code></pre>

##### Calling get_msf() from command-line

<pre><code> python vfeedcli.py -m get_msf CVE-2013-1347
</code></pre>

<pre><code> [
    {
        "file": "metasploit-framework/modules/exploits/windows/browser/ie_cgenericelement_uaf.rb", 
        "id": "ie_cgenericelement_uaf.rb", 
        "title": "MS13-038 Microsoft Internet Explorer CGenericElement Object Use-After-Free Vulnerability"
    }
]
</code></pre>

##### Search function

The search class has been introduced with the version 0.5.0 and updated with 0.6.0. It uses basic search techniques but looks very promising especially when it comes to digging into CPEs information. In fact, this class will evolve into a more decent API with support of more methods.

For now, it could be useful to search for CVE, CPE, CWE, OVAL and free text. One more thing, you need to be familiar with the CPE (Common Platform Enumeration), CWE (Common Weakness Enumeration) and OVAL (Open Vulnerability Assessment Language) syntaxes. If you are not, it's never late to learn something new.

With API 0.7.0, the search function has been upgraded to accept 2 arguments (keys and entry) and to return the result as JSON content. 
The available keys are: cve, cpe, oval, cwe and text.

<pre><code> python vfeedcli.py -s cve CVE-2013-1347
</code></pre>

 <pre><code>[
  {
    "summary": "Microsoft Internet Explorer 8 does not properly handle objects in memory, which allows remote attackers to execute arbitrary code by accessing an object that (1) was not properly allocated or (2) is deleted, as exploited in the wild in May 2013.", 
    "exploits": {
      "metasploit": [
        {
          "id": "ie_cgenericelement_uaf.rb", 
          "file": "metasploit-framework/modules/exploits/windows/browser/ie_cgenericelement_uaf.rb", 
          "title": "MS13-038 Microsoft Internet Explorer CGenericElement Object Use-After-Free Vulnerability"
        }
      ], 
      "exploitdb": [
        {
          "url": "http://www.exploit-db.com/exploits/25294", 
          "id": 25294, 
          "file": ""
        }
      ]
    }, 
    "id": "CVE-2013-1347", 
    "modified": "2013-12-30T23:22:23.870-05:00", 
    "published": "2013-05-05T07:07:00.527-04:00"
  }
]
</code></pre>

As shown above, the method returns a JSON content with CVE information. Since API 0.7.0, the result may contain reference to exploits. I intentionally included the exploits trigger to focus your attention on the exploitable CVEs. 

Now let's see how we can leverage the search to get CPEs information. For this first example, i choose an industrial switch RuggedCom The CPEs for Ruggedcom switches maybe look like `cpe:/o:ruggedcom` or `cpe:/o:siemens:ruggedcom_rugged_operating_system`. Let's say your are facing a RuggedCom switch during a pentesting assignment. Here where the search class comes into play. Let's start with the first CPE.

<pre><code> python vfeedcli.py --search -s cpe cpe:/o:ruggedcom
</code></pre>

<pre><code>[
  {
    "cpe:/o:ruggedcom:ros:3.9": {
      "vulnerability": [
        "CVE-2012-1803"
      ], 
      "exploits": {
        "metasploit": [
          [
            {
              "id": "telnet_ruggedcom.rb", 
              "file": "metasploit-framework/modules/auxiliary/scanner/telnet/telnet_ruggedcom.rb", 
              "title": "RuggedCom Telnet Password Generator"
            }
          ]
        ]
      }
    }
  }, 
  {
    "cpe:/o:ruggedcom:ros:3.8": {
      "vulnerability": [
        "CVE-2012-1803"
      ], 
      "exploits": {
        "metasploit": [
          [
            {
              "id": "telnet_ruggedcom.rb", 
              "file": "metasploit-framework/modules/auxiliary/scanner/telnet/telnet_ruggedcom.rb", 
              "title": "RuggedCom Telnet Password Generator"
            }
          ]
        ]
      }
    }
  }, 
  {
    "cpe:/o:ruggedcom:ros:3.7": {
      "vulnerability": [
        "CVE-2012-1803"
      ], 
      "exploits": {
        "metasploit": [
          [
            {
              "id": "telnet_ruggedcom.rb", 
              "file": "metasploit-framework/modules/auxiliary/scanner/telnet/telnet_ruggedcom.rb", 
              "title": "RuggedCom Telnet Password Generator"
            }
          ]
        ]
      }
    }
  }, 
  {
    "cpe:/o:ruggedcom:ros:3.3": {
      "vulnerability": [
        "CVE-2012-1803"
      ], 
      "exploits": {
        "metasploit": [
          [
            {
              "id": "telnet_ruggedcom.rb", 
              "file": "metasploit-framework/modules/auxiliary/scanner/telnet/telnet_ruggedcom.rb", 
              "title": "RuggedCom Telnet Password Generator"
            }
          ]
        ]
      }
    }
  }, 
  {
    "cpe:/o:ruggedcom:ros:3.2": {
      "vulnerability": [
        "CVE-2012-1803", 
        "CVE-2012-2441"
      ], 
      "exploits": {
        "metasploit": [
          [
            {
              "id": "telnet_ruggedcom.rb", 
              "file": "metasploit-framework/modules/auxiliary/scanner/telnet/telnet_ruggedcom.rb", 
              "title": "RuggedCom Telnet Password Generator"
            }
          ]
        ]
      }
    }
  }, 
  {
    "cpe:/o:ruggedcom:ros:3.10": {
      "vulnerability": [
        "CVE-2012-1803"
      ], 
      "exploits": {
        "metasploit": [
          [
            {
              "id": "telnet_ruggedcom.rb", 
              "file": "metasploit-framework/modules/auxiliary/scanner/telnet/telnet_ruggedcom.rb", 
              "title": "RuggedCom Telnet Password Generator"
            }
          ]
        ]
      }
    }
  }
]
</code></pre>

Bingo. Let's see what it says. First, the method returns JSON content bundled with all CPEs that looks like the input. In SQLite query language, it means i used the like statement.

But still, the search enumerates the 6 found CPEs which are: 
* cpe:/o:ruggedcom:ros:3.10
* cpe:/o:ruggedcom:ros:3.9
* cpe:/o:ruggedcom:ros:3.8
* cpe:/o:ruggedcom:ros:3.7
* cpe:/o:ruggedcom:ros:3.3
* cpe:/o:ruggedcom:ros:3.2

And identifies 2 unique CVEs 
* CVE-2012-1803 
* CVE-2012-2441

The best part here is we know there are few exploits we can levegare to break into the RuggedCom switch if it fits the version you found during your engagement. This search results shows how it is easy to link between CPE, CVE and Metasploit information. 

Beautiful isnt it ?

Now let's try one of the favorite social engineering attacks: Crafting a malicious PDF. During an engagement, your customer may allow you to use SE techniques to test for the awareness maturity level. And you found out by some means that they are using Adobe Reader 8.1.x.

<pre><code> python vfeedcli.py --search CPE:/a:adobe:acrobat:8.1.2
</code></pre>

<pre><code> [
  {
    "cpe:/a:adobe:acrobat:8.1.2:unknown:standard": {
      "vulnerability": [
        "CVE-2008-4812", 
        "CVE-2008-4813", 
        "CVE-2008-4814", 
        "CVE-2008-4815", 
        "CVE-2008-4816", 
        "CVE-2008-4817"
      ], 
      "exploits": {
        "metasploit": []
      }
    }
  }, 
  {
    "cpe:/a:adobe:acrobat:8.1.2:unknown:professional": {
      "vulnerability": [
        "CVE-2008-4812", 
        "CVE-2008-4813", 
        "CVE-2008-4814", 
        "CVE-2008-4815", 
        "CVE-2008-4816", 
        "CVE-2008-4817"
      ], 
      "exploits": {
        "metasploit": []
      }
    }
  }, 
................ SNIP ................
  {
    "cpe:/a:adobe:acrobat:8.1.2": {
      "vulnerability": [
        "CVE-2008-2992", 
        "CVE-2009-0193", 
        "CVE-2009-0198", 
        "CVE-2009-0509", 
        "CVE-2009-0510", 
        "CVE-2009-0511", 
        "CVE-2009-0512", 
        "CVE-2009-0658", 
        "CVE-2009-0888", 
        "CVE-2009-0889", 
        "CVE-2009-0927", 
        "CVE-2009-0928", 
        "CVE-2009-1061", 
        "CVE-2009-1855", 
        "CVE-2009-1856", 
        "CVE-2009-1857", 
        "CVE-2009-1858", 
        "CVE-2009-1859", 
        "CVE-2009-1861", 
        "CVE-2009-2028", 
        "CVE-2009-2979", 
        "CVE-2009-2980", 
        "CVE-2009-2981", 
        "CVE-2009-2982", 
        "CVE-2009-2983", 
        "CVE-2009-2984", 
        "CVE-2009-2985", 
        "CVE-2009-2986", 
        "CVE-2009-2987", 
        "CVE-2009-2988", 
        "CVE-2009-2989", 
        "CVE-2009-2990", 
        "CVE-2009-2991", 
        "CVE-2009-2992", 
        "CVE-2009-2993", 
        "CVE-2009-2994", 
        "CVE-2009-2995", 
        "CVE-2009-2996", 
        "CVE-2009-2997", 
        "CVE-2009-2998", 
        "CVE-2009-3431", 
        "CVE-2009-3458", 
        "CVE-2009-3459", 
        "CVE-2009-3460", 
        "CVE-2009-3462", 
        "CVE-2009-3953", 
        "CVE-2009-3954", 
        "CVE-2009-3955", 
        "CVE-2009-3956", 
        "CVE-2009-3957", 
        "CVE-2009-3958", 
        "CVE-2009-3959", 
        "CVE-2009-4324", 
        "CVE-2010-0186", 
        "CVE-2010-0190", 
        "CVE-2010-0191", 
        "CVE-2010-0192", 
        "CVE-2010-0193", 
        "CVE-2010-0194", 
        "CVE-2010-0195", 
        "CVE-2010-0196", 
        "CVE-2010-0197", 
        "CVE-2010-0198", 
        "CVE-2010-0199", 
        "CVE-2010-0201", 
        "CVE-2010-0202", 
        "CVE-2010-0203", 
        "CVE-2010-0204", 
        "CVE-2010-1278", 
        "CVE-2010-1285", 
        "CVE-2010-1295", 
        "CVE-2010-2168", 
        "CVE-2010-2201", 
        "CVE-2010-2202", 
        "CVE-2010-2204", 
        "CVE-2010-2205", 
        "CVE-2010-2206", 
        "CVE-2010-2207", 
        "CVE-2010-2208", 
        "CVE-2010-2209", 
        "CVE-2010-2210", 
        "CVE-2010-2211", 
        "CVE-2010-2212", 
        "CVE-2010-2883", 
        "CVE-2010-2884", 
        "CVE-2010-2888", 
        "CVE-2010-2889", 
        "CVE-2010-2890", 
        "CVE-2010-3619", 
        "CVE-2010-3620", 
        "CVE-2010-3621", 
        "CVE-2010-3622", 
        "CVE-2010-3623", 
        "CVE-2010-3624", 
        "CVE-2010-3625", 
        "CVE-2010-3626", 
        "CVE-2010-3627", 
        "CVE-2010-3628", 
        "CVE-2010-3629", 
        "CVE-2010-3630", 
        "CVE-2010-3631", 
        "CVE-2010-3632", 
        "CVE-2010-3656", 
        "CVE-2010-3657", 
        "CVE-2010-3658", 
        "CVE-2010-4091", 
        "CVE-2011-0562", 
        "CVE-2011-0563", 
        "CVE-2011-0564", 
        "CVE-2011-0565", 
        "CVE-2011-0566", 
        "CVE-2011-0567", 
        "CVE-2011-0568", 
        "CVE-2011-0570", 
        "CVE-2011-0585", 
        "CVE-2011-0586", 
        "CVE-2011-0587", 
        "CVE-2011-0588", 
        "CVE-2011-0589", 
        "CVE-2011-0590", 
        "CVE-2011-0591", 
        "CVE-2011-0592", 
        "CVE-2011-0593", 
        "CVE-2011-0594", 
        "CVE-2011-0595", 
        "CVE-2011-0596", 
        "CVE-2011-0598", 
        "CVE-2011-0599", 
        "CVE-2011-0600", 
        "CVE-2011-0602", 
        "CVE-2011-0603", 
        "CVE-2011-0604", 
        "CVE-2011-0605", 
        "CVE-2011-0606", 
        "CVE-2011-2094", 
        "CVE-2011-2095", 
        "CVE-2011-2096", 
        "CVE-2011-2097", 
        "CVE-2011-2098", 
        "CVE-2011-2099", 
        "CVE-2011-2100", 
        "CVE-2011-2101", 
        "CVE-2011-2103", 
        "CVE-2011-2104", 
        "CVE-2011-2105", 
        "CVE-2011-2106", 
        "CVE-2011-2431", 
        "CVE-2011-2432", 
        "CVE-2011-2433", 
        "CVE-2011-2434", 
        "CVE-2011-2435", 
        "CVE-2011-2436", 
        "CVE-2011-2437", 
        "CVE-2011-2438", 
        "CVE-2011-2439", 
        "CVE-2011-2440", 
        "CVE-2011-2441", 
        "CVE-2011-2442", 
        "CVE-2011-2462"
      ], 
      "exploits": {
        "metasploit": [
          [
            {
              "id": "adobe_utilprintf.rb", 
              "file": "metasploit-framework/modules/exploits/windows/browser/adobe_utilprintf.rb", 
              "title": "Adobe util.printf() Buffer Overflow"
            }
          ], 
          [
            {
              "id": "adobe_geticon.rb", 
              "file": "metasploit-framework/modules/exploits/windows/browser/adobe_geticon.rb", 
              "title": "Adobe Collab.getIcon() Buffer Overflow"
            }
          ], 
          [
            {
              "id": "adobe_u3d_meshcont.rb", 
              "file": "metasploit-framework/modules/exploits/multi/fileformat/adobe_u3d_meshcont.rb", 
              "title": "Adobe U3D CLODProgressiveMeshDeclaration Array Overrun"
            }
          ], 
          [
            {
              "id": "adobe_flatedecode_predictor02.rb", 
              "file": "metasploit-framework/modules/exploits/windows/browser/adobe_flatedecode_predictor02.rb", 
              "title": "Adobe FlateDecode Stream Predictor 02 Integer Overflow"
            }
          ], 
          [
            {
              "id": "adobe_u3d_meshdecl.rb", 
              "file": "metasploit-framework/modules/exploits/windows/fileformat/adobe_u3d_meshdecl.rb", 
              "title": "Adobe U3D CLODProgressiveMeshDeclaration Array Overrun"
            }
          ], 
          [
            {
              "id": "adobe_media_newplayer.rb", 
              "file": "metasploit-framework/modules/exploits/windows/browser/adobe_media_newplayer.rb", 
              "title": "Adobe Doc.media.newPlayer Use After Free Vulnerability"
            }
          ], 
          [
            {
              "id": "adobe_cooltype_sing.rb", 
              "file": "metasploit-framework/modules/exploits/windows/browser/adobe_cooltype_sing.rb", 
              "title": "Adobe CoolType SING Table uniqueName Stack Buffer Overflow"
            }
          ], 
          [
            {
              "id": "adobe_reader_u3d.rb", 
              "file": "metasploit-framework/modules/exploits/windows/fileformat/adobe_reader_u3d.rb", 
              "title": "Adobe Reader U3D Memory Corruption Vulnerability"
            }
          ]
        ]
      }
    }
  }
]
</code></pre>

Let's target the `cpe:/a:adobe:acrobat:8.1.2`. The search a bunch of CVEs with their associated metasploit exploits. Basically, you have everything to craft your attack. 

The search class offers as well the ability to ferret out for OVAL ids. Here is an example:

<pre><code>python vfeedcli.py -s oval oval:org.mitre.oval:def:17538</code></pre>

<pre><code>[
  {
    "oval:org.mitre.oval:def:17538": {
      "vulnerability": [
        "CVE-2008-2376", 
        "CVE-2008-3443", 
        "CVE-2008-3655", 
        "CVE-2008-3656", 
        "CVE-2008-3657", 
        "CVE-2008-3790", 
        "CVE-2008-1447", 
        "CVE-2008-3905"
      ]
    }
  }
] 
</code></pre>

Let's leverage now the search method and look for vulnerabilities with default passwords.

<pre><code>python vfeedcli.py -s text "default password"</code></pre>

The result will be such as:

<pre><code>[
  {
    "default password": {
      "vulnerability": [
        "CVE-2016-6530 : Dentsply Sirona (formerly Schick) CDR Dicom 5 and earlier has default passwords for the sa and cdr accounts, which allows remote attackers to obtain administrative access by leveraging knowledge of these passwords.", 
        "CVE-2016-2331 : The web interface on SysLINK SL-1000 Machine-to-Machine (M2M) Modular Gateway devices with firmware before 01A.8 has a default password, which makes it easier for remote attackers to obtain access via unspecified vectors.", 
        "CVE-2016-2286 : Moxa MiiNePort_E1_4641 devices with firmware 1.1.10 Build 09120714, MiiNePort_E1_7080 devices with firmware 1.1.10 Build 09120714, MiiNePort_E2_1242 devices with firmware 1.1 Build 10080614, MiiNePort_E2_4561 devices with firmware 1.1 Build 10080614, and MiiNePort E3 devices with firmware 1.0 Build 11071409 have a blank default password, which allows remote attackers to obtain access via unspecified vectors.", 
        "CVE-2016-0930 : Pivotal Cloud Foundry (PCF) Ops Manager before 1.6.19 and 1.7.x before 1.7.10, when vCloud or vSphere is used, has a default password for compilation VMs, which allows remote attackers to obtain SSH access by connecting within an installation-time period during which these VMs exist.", 
        "CVE-2015-8611 : BIG-IP LTM, AAM, AFM, Analytics, APM, ASM, DNS, Link Controller, and PEM 12.0.0 before HF1 on the 2000, 4000, 5000, 7000, and 10000 platforms do not properly sync passwords with the Always-On Management (AOM) subsystem, which might allow remote attackers to obtain login access to AOM via an (1) expired or (2) default password.", 
        "CVE-2015-7856 : OpenNMS has a default password of rtc for the rtc account, which makes it easier for remote attackers to obtain access by leveraging knowledge of the credentials.", 

 ....... SNIP ........

        "CVE-2001-1424 : Alcatel Speed Touch ADSL modem running firmware KHDSAA.108, KHDSAA.132, KHDSBA.133, and KHDSAA.134 has a blank default password, which allows remote attackers to gain unauthorized access.", 
        "CVE-2001-0645 : Symantec/AXENT NetProwler 3.5.x contains several default passwords, which could allow remote attackers to (1) access to the management tier via the \"admin\" password, or (2) connect to a MySQL ODBC from the management tier using a blank password.", 
        "CVE-2000-0109 : The mcsp Client Site Processor system (MultiCSP) in Standard and Poor s ComStock is installed with several accounts that have no passwords or easily guessable default passwords.", 
        "CVE-2000-0038 : glFtpD includes a default glftpd user account with a default password and a UID of 0.", 
        "CVE-1999-1355 : BMC Patrol component, when installed with Compaq Insight Management Agent 4.23 and earlier, or Management Agents for Servers 4.40 and earlier, creates a PFCUser account with a default password and potentially dangerous privileges.", 
        "CVE-1999-0954 : WWWBoard has a default username and default password.", 
        "CVE-1999-0677 : The WebRamp web administration utility has a default password."
      ]
    }
  }
]

</code></pre> 
