> Documentation version 0.6.0

> Applied to version beta 0.6.0  and above (until otherwise noted)

vFeed Frameword consists of a python API library to either use as a module, called from your software or directly from command line. In addition to the library, a SQLite database that stores different mapping tables is also provided.

Bear in mind that it is always possible to develop your own API in another language. At the time of this writing, the only official library is written in python. The reasons for this choice are various:

* Python is a quite easy to learn and I hope that other skilled developers and contributors will help to optimize and to extend the features.
* Numerous security tools are developed in python or can easily import plugins in this language. Therefore, it will be easier to implement the methods that come with vFeed Framework API.
* It is written to be deployed with other pentesting distribution such as Kali, Samurai, NetHunter, FruityWifi etc. In fact, those Linux distribs have all the dependencies needed to make vFeed running without issues.

For more information about the available methods and what results they return, please refer to [https://github.com/toolswatch/vFeed/wiki/vFeed-methods](vFeed Methods). It discusses the requirements in detail.

With the newest **API 0.6.0**, the code was completely reviewed and refactored. It introduces several changes. The  `api_calls.py` python script highlights how the main methods could be leveraged from your scripts. Otherwise, `vfeedcli.py -h` displays the help. 

In order to ensure a complete compliance with services and tools that already rely on vFeed.db (The Correlated Community Vulnerability and Threat Database) to extract information, the database structure was not modified.

### vFeed was reported perfectly working on a wide plethora of platforms:
===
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

> Nota: if you have succeeded to make vFeed running without trouble in other OSes than listed above, please let me know at `hacker at toolswatch dot org`.

### Installation

Installing vFeed could be achieved using the following git command:

`git clone https://github.com/toolswatch/vFeed.git`

**or**

By downloading a zipped version of the master repository from this location >> [https://github.com/toolswatch/vFeed/archive/master.zip](https://github.com/toolswatch/vFeed/archive/master.zip)

### Prerequisites

As explained above, vFeed consists of a python library and a SQLite database (vFeed.db) that stores the multiple mapping tables with the associated metadata. Therefore, the database is a mandatory masterpiece of the vFeed framework.

First time, and after retrieving the vFeed API code source, invoking the methods by any means (see below) will raise the following error:

<pre><code>WARNING - vfeed.db is missing.
</code></pre>

You have 2 ways to get a fresh copy of the vfeed.db:
* **Automated**: Using the method`python vfeedcli.py -u or python vfeedcli.py --update`. It will connect to the primary repository and download a compressed file (tar.gz). Do not interrupt the process. The database should be available unless an exception is raised. If so, consider opening a ticket and describe as detailed as possible the issue. (The support of proxy will be implemented shortly)  
* **Manual**: Pointing your browser to the primary database location >> [http://www.toolswatch.org/vfeed/vfeed.db.tgz] (http://www.toolswatch.org/vfeed/vfeed.db.tgz). Then extract it into the root directory of your vFeed API.

### Invoking as API
===
The `api_calls.py` demonstrates the ability to call a method, which will be querying the data from your own programs/scripts by importing the appropriate library. Let’s see how it operates through some examples.

##### Creating the instance

Before digging into importing the classes, the newest **API v0.6.0** comes with few changes. In fact, the oldest `api.py` has been splitted into 7 classes for the sake of simplicity and code readibility. The new introduced classes are:
* `lib.core.methods.info.py`: Used to render information about CVE alongside other open standards (CWE, CPE, CAPEC).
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

The `lib.core.methods.info.py` class comes with 5 methods that could be leveraged to dig into CVE information.
* get_capec
* get_category
* get_cpe
* get_cve
* get_cwe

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
        "access complexity": "low", 
        "access vector": "network", 
        "authentication": "none", 
        "availability impact": "none", 
        "base": "5.0", 
        "confidentiality impact": "partial", 
        "exploit": "10.0", 
        "impact": "2.9", 
        "integrity impact": "none"
    }
]
</code></pre>

This method returns a JSON content with 9 keys : base, impact, exploit and vectors (access vector, access complexity, authentication, confidentiality impact, integrity impact and availability impact).

The CveRisk comes as well with another method get_severity which adds more information to the CVSS. Here is an example:

<pre><code>from lib.core.methods import CveRisk
cve = " CVE-2008-4250"
severity = CveRisk(cve).get_severity()
print severity
</code></pre>

The JSON output is:
<pre><code>[
    {
        "CVSS v2": [
            {
                "impact": "10.0", 
                "access complexity": "low", 
                "confidentiality impact": "complete", 
                "exploit": "10.0", 
                "authentication": "none", 
                "access vector": "network", 
                "base": "10.0", 
                "integrity impact": "complete", 
                "availability impact": "complete"
            }
        ], 
        "severity": "High", 
        "Top alert": [
            {
                "id": "CWE-691", 
                "title": "Insufficient Control Flow Management"
            }
        ], 
        "Top vulnerable": true
    }
]</code></pre>

Top vulnerable means CVSS base, impact and exploit are set to 10.0.

##### Exporting JSON

First, you have to create a new instance with the appropriate class.

The following code shows how to create a ExportJson() class instance.

<pre><code>from lib.core.methods ExportJson
cve = "CVE-2014-0160"
export = ExportJson(cve).json_dump()
print export
</code></pre>

The JSON will look like the [following](http://www.toolswatch.org/vfeed/CVE_2014_0160.json)


##### Exporting XML 

Will be updated sooner.

### Command-line based 

vFeed is easily integrated with pentesting labs environment such as Kali, Watobo, Samurai or any OS/device with Python 2.7 such as pwnpad or beaglebone. For this reason, it could be invoked from a command-line. [`vfeedcli.py`] (https://github.com/toolswatch/vFeed/blob/master/vfeedcli.py) is available for this purpose. 

Just run the `vfeedcli.py` in your terminal (linux or windows) without any arguments. A simple help will quickly indicate the 2 arguments are mandatory.

<pre><code>-----------------------------------------------------------------------------
vFeed - Open Source Cross-linked and Aggregated Local Vulnerability Database
                                                               version 0.5.0
                                         https://github.com/toolswatch/vFeed
-----------------------------------------------------------------------------

[usage 1]: python vfeedcli.py <Method> <CVE>

[info] Available vFeed methods:
Information  ==> get_cve | get_cpe | get_cwe | get_capec | get_category | get_iavm
References   ==> get_refs | get_scip | get_osvdb | get_certvn | get_bid
Risk         ==> get_risk | get_cvss
Patchs 1/2   ==> get_ms | get_kb | get_aixapar | get_redhat | get_suse | get_debian | get_hp
Patchs 2/2   ==> get_mandriva | get_cisco | get_ubuntu | get_gentoo | get_fedora | get_vmware
Assessment   ==> get_oval | get_nmap | get_nessus | get_openvas 
Defense      ==> get_snort | get_suricata
Exploitation ==> get_milw0rm | get_edb | get_saint | get_msf | get_d2

----------
[usage 2]: python vfeedcli.py export <CVE>
[info]: This method will export the CVE as vFeed XML format

----------
[usage 3]: python vfeedcli.py search <CVE> | <CPE>
[info]: This method searches for CVE or CPE. It returns useful information that will help you dig deeper.

----------
[usage 4]: python vfeedcli.py stats or latest_cve
[info]: Available stats methods
Global statistics   ==> get_stats
Latest Added CVEs   ==> get_latest 

----------
[Update]: python vfeedcli.py update
[info]: This method will update the SQLite vfeed database to its latest release
</code></pre>

* **Api Method** : basically these are the methods implemented within the [`vfeed\api.py`] (https://github.com/toolswatch/vFeed/blob/master/vfeed/api.py) which is the main class. The available methods to date are shown above (get_cve ....export)
* **CVE_id** : this is the [CVE] (http://cve.mitre.org/) which stands or **C**ommon **V**ulnerability **E**numeration identifier (ex: CVE-2013-2324)

##### Calling get_cve() from command-line

<pre><code> python vfeedcli.py get_cve CVE-2013-1347
</code></pre>

For this example, i called the method `get_cve` to verify **CVE-2013-1347** basic information.

The result values should be: 

* [summary]: Microsoft Internet Explorer 8 does not properly handle objects in memory, which allows remote attackers to execute arbitrary code by accessing an object that (1) was not properly allocated or (2) is deleted, as exploited in the wild in May 2013.
* [published]: 2013-05-05T07:07:00.527-04:00
* [modified]: 2013-05-15T23:35:29.683-04:00

##### Calling get_risk() from command-line

<pre><code>python vfeedcli.py get_risk CVE-2013-1347

Severity: High
Top vulnerablity: False
PCI compliance: Failed
is Top alert: Insufficient Control Flow Management 
</code></pre>

##### Calling get_saint() from command-line

<pre><code> python vfeedcli.py get_saint CVE-2013-1347
</code></pre>
* [saintexploit_id]: exploit_info/ie_cgenericelement_memory_corruption
* [saintexploit_title]: Internet Explorer CGenericElement Object Use-after-free Vulnerability
* [saintexploit_file]: http://www.saintcorporation.com/cgi-bin/exploit_info/ie_cgenericelement_memory_corruption
* [stats] 1 SaintExploit id(s)

##### Calling get_msf() from command-line

<pre><code> python vfeedcli.py get_msf CVE-2013-1347
</code></pre>

* [msf_id]: ie_cgenericelement_uaf.rb
* [msf_title]: MS13-038 Microsoft Internet Explorer CGenericElement Object Use-After-Free Vulnerability
* [msf_file]: metasploit-framework/modules/exploits/windows/browser/ie_cgenericelement_uaf.rb
* [stats] 1 MSF Exploit id(s)

##### Exporting to vFeed XML format

<pre><code> python vfeedcli.py export CVE-2013-1347
</code></pre>

* [info] vFeed xml file CVE_2013_1347.xml exported for CVE-2013-1347

The vFeed XML format is generated and ready to be consumed (using your script) or just edit it (with an XML reader as Firefox or IE).

The XML file is easy to interpret and contains different sections

* **The Entry ID**: with CVE id, vFeed id, description, issue date and link to the original identifier.
* **The Vulnerability References**: References related to the CVE
* **Vulnerable Targets**: Listing of CPE (Common Platform Enumeration)
* **Risk Scoring Evaluation**: The security status (high, moderate or low), CVSS (base, exploit, impact), Top Vulnerable (True : if CVSS(base, exploit, impact) eq 10 | False : either), PCI Compliance (Passed/Failed)
* **Patch Management**: Patch References IDs from Vendors
* **Attack and Weaknesses Categories**: Listing of CWE (Common Weakness Enumeration)
* **Assessment and security Tests**: Enumeration of all scripts that could be leveraged to check/test the vulnerability (OVAL ids, Nessus Scripts, Exploits (EDB, SaintCorpotation, Metasploit) ....)

##### Searching for occurrences

The search class has been introduced with the version 0.5.0. It uses basic search techniques (only one keyword cve or cpe) but looks very promising especially when it comes to digging into CPEs information. In fact, this class will evolve into a more decent and sophisticated CPE api with support of more methods (as the CVE one)

For now, it could be useful to search for CPEs and CVE with levegaring the existence of exploits (Metasploit and ExploitDB). In fact, the search method acts like a decision maker and the trigger is the availability of exploits. 

_One more thing, you need to be familiar with the CPE (Common Platform Enumeration) syntaxes. If you are not, it's never late to learn something new. Point your browser to CPE Mitre website (http://cpe.mitre.org/specification/#naming)._

<pre><code> python vfeedcli.py search CVE-2014-0160
</code></pre>

 <pre><code>[+] Querying information for CVE-2014-0160 ...
	[-] The (1) TLS and (2) DTLS implementations in OpenSSL 1.0.1 before 1.0.1g ....
	[!] 2 Metasploit Exploit(s) Found
	[!] 4 Exploit DB sploits Found

[INFO] Try vfeedcli.py export CVE-2014-0160 for more information !!
</code></pre>

As shown above, the method returns CVE information and leverages the availability of exploits. As a matter of fact, the `get_cve` and `get_msf` may give the same level of information. As for myself, i would prefer to export the CVE into the vFeed XML format. 

Now let's see how we can leverage the search to get CPEs information. For this first example, i choose an Industrial Switch RuggedCom. The CPEs for Ruggedcom switches maybe look like `cpe:/o:ruggedcom` or `cpe:/o:siemens:ruggedcom_rugged_operating_system`. Let's say your are facing a RuggedCom switch during a pentesting. Here where the search class comes into play. Let's start with the first CPE.

<pre><code> python vfeedcli.py search cpe:/o:ruggedcom
</code></pre>

<pre><code>[+] Querying information for cpe:/o:ruggedcom ...
	 [-] Total Unique CVEs        [2] 
	 [-] Total Found CPEs         [6] 
[+] Gathering information ... 
	[-] cpe:/o:ruggedcom:ros:3.9
		[-] CVE-2012-1803 | CVSS Base :8.5
			[->] RuggedCom Rugged Operating System (ROS) 3.10.x and ....
			[!] 1 Metasploit Exploit(s) Found
			[!] 1 Exploit DB sploits Found
	[-] cpe:/o:ruggedcom:ros:3.8
		[-] CVE-2012-1803 | CVSS Base :8.5
			[->] RuggedCom Rugged Operating System (ROS) 3.10.x and ....
			[!] 1 Metasploit Exploit(s) Found
			[!] 1 Exploit DB sploits Found
	[-] cpe:/o:ruggedcom:ros:3.7
		[-] CVE-2012-1803 | CVSS Base :8.5
			[->] RuggedCom Rugged Operating System (ROS) 3.10.x and ....
			[!] 1 Metasploit Exploit(s) Found
			[!] 1 Exploit DB sploits Found
	[-] cpe:/o:ruggedcom:ros:3.3
		[-] CVE-2012-1803 | CVSS Base :8.5
			[->] RuggedCom Rugged Operating System (ROS) 3.10.x and ....
			[!] 1 Metasploit Exploit(s) Found
			[!] 1 Exploit DB sploits Found
	[-] cpe:/o:ruggedcom:ros:3.2
		[-] CVE-2012-1803 | CVSS Base :8.5
			[->] RuggedCom Rugged Operating System (ROS) 3.10.x and ....
			[!] 1 Metasploit Exploit(s) Found
			[!] 1 Exploit DB sploits Found
		[-] CVE-2012-2441 | CVSS Base :8.5
			[->] RuggedCom Rugged Operating System (ROS) before 3.3 ....
	[-] cpe:/o:ruggedcom:ros:3.10
		[-] CVE-2012-1803 | CVSS Base :8.5
			[->] RuggedCom Rugged Operating System (ROS) 3.10.x and ....
			[!] 1 Metasploit Exploit(s) Found
			[!] 1 Exploit DB sploits Found
</code></pre>

Bingo. Let's see what it says. First, the method does a quick stats and displays the total unique CVEs and CPEs. It will gather all cpe that looks like the input. In SQLite query language, it means i used the like statement. This could be seen as a limitation by some folks since the class supports only 1 keyword. This will be fixed in the coming releases. 

But still, the search enumerates the 6 found CPEs which are 
* cpe:/o:ruggedcom:ros:3.9
* cpe:/o:ruggedcom:ros:3.8
* cpe:/o:ruggedcom:ros:3.7
* cpe:/o:ruggedcom:ros:3.3
* cpe:/o:ruggedcom:ros:3.2
* cpe:/o:ruggedcom:ros:3.10

and identifies 2 unique CVEs 
* CVE-2012-1803 
* CVE-2012-2441

The best part here is we know there are some exploits we can levegare to break into the RuggedCom switch if it fits the version you found during your engagement. Again to gather more information, we will use the other methods that come with vFeed such as:

<pre><code> python vfeedcli.py get_msf CVE-2012-1803 
</code></pre>

<pre><code>msf_id: telnet_ruggedcom.rb
msf_title: RuggedCom Telnet Password Generator
msf_file: metasploit-framework/modules/auxiliary/scanner/telnet/telnet_ruggedcom.rb

[stats] 1 Metasploit Exploits/Plugins
</code></pre>

Et voila, you know what exploit you can use `metasploit-framework/modules/auxiliary/scanner/telnet/telnet_ruggedcom.rb`

Beautiful isnt it ?

Now let's try one of the favorite social engineering attacks: Crafting a malicious PDF. During an engagement, your customer may allow you to use SE techniques to test for the awareness maturity level. And you found out by some means that they are using Adobe Reader 8.1.x (seems old but it happens trust me)

<pre><code> python vfeedcli.py search CPE:/a:adobe:acrobat:8.1.2
</code></pre>

<pre><code>[+] Querying information for cpe:/a:adobe:acrobat:8.1.2 ...
	 [-] Total Unique CVEs        [166] 
	 [-] Total Found CPEs         [7] 
[+] Gathering information ... 
	[-] cpe:/a:adobe:acrobat:8.1.2:unknown:standard
		[-] CVE-2008-4812 | CVSS Base :9.3
			[->] Array index error in Adobe Reader and ....
		[-] CVE-2008-4813 | CVSS Base :9.3
			[->] Adobe Reader and Acrobat 8.1.2 and earlier, ....
		[-] CVE-2008-4814 | CVSS Base :9.3
			[->] Unspecified vulnerability in a JavaScript method in ....
		[-] CVE-2008-4815 | CVSS Base :7.5
			[->] Untrusted search path vulnerability in Adobe Reader ....
		[-] CVE-2008-4816 | CVSS Base :4.3
			[->] Unspecified vulnerability in the Download Manager in ....
		[-] CVE-2008-4817 | CVSS Base :9.3
			[->] The Download Manager in Adobe Acrobat Professional ....
.... SNIP
[-] cpe:/a:adobe:acrobat:8.1.2
		[-] CVE-2008-2992 | CVSS Base :9.3
			[->] Stack-based buffer overflow in Adobe Acrobat and ....
			[!] 1 Metasploit Exploit(s) Found
			[!] 1 Exploit DB sploits Found
		[-] CVE-2009-0193 | CVSS Base :9.3
			[->] Heap-based buffer overflow in Adobe Acrobat Reader ....
		[-] CVE-2009-0198 | CVSS Base :9.3
			[->] Heap-based buffer overflow in the JBIG2 filter ....
		[-] CVE-2009-0509 | CVSS Base :9.3
			[->] Heap-based buffer overflow in the JBIG2 filter ....
		[-] CVE-2009-0510 | CVSS Base :9.3
			[->] Heap-based buffer overflow in the JBIG2 filter ....
		[-] CVE-2009-0511 | CVSS Base :9.3
			[->] Heap-based buffer overflow in the JBIG2 filter ....
		[-] CVE-2009-0512 | CVSS Base :9.3
			[->] Heap-based buffer overflow in the JBIG2 filter ....
		[-] CVE-2009-0658 | CVSS Base :9.3
			[->] Buffer overflow in Adobe Reader 9.0 and ....
		[-] CVE-2009-0888 | CVSS Base :9.3
			[->] Heap-based buffer overflow in the JBIG2 filter ....
		[-] CVE-2009-0889 | CVSS Base :9.3
			[->] Heap-based buffer overflow in the JBIG2 filter ....
		[-] CVE-2009-0927 | CVSS Base :9.3
			[->] Stack-based buffer overflow in Adobe Reader and ....
			[!] 1 Metasploit Exploit(s) Found
			[!] 1 Exploit DB sploits Found
		[-] CVE-2009-0928 | CVSS Base :10.0		
                SNIP ....
</code></pre>

Let's target the `cpe:/a:adobe:acrobat:8.1.2`. The CVE-2008-2992 and CVE-2009-0927 look just fine since both have metasploit exploits. Leveraging the vFeed methods `get_cve` and `get_msf`, you'll learn that they are suitable to craft a malicious pdf.
 
<pre><code> python vfeecli get_cve CVE-2008-2992

description: Stack-based buffer overflow in Adobe Acrobat and Reader 8.1.2 and earlier allows remote attackers to execute arbitrary code via a PDF file that calls the util.printf JavaScript function with a crafted format string argument, a related issue to CVE-2008-1104.
published: 2008-11-04T13:29:47.667-05:00
modified: 2013-08-27T02:03:01.633-04:00

python vfeedcli.py get_msf CVE-2008-2992
 ------- 
id:adobe_utilprintf.rb
title:Adobe util.printf() Buffer Overflow
file:metasploit-framework/modules/exploits/windows/fileformat/adobe_utilprintf.rb
 
python vfeedcli.py get_msf CVE-2009-0927
 ------- 
id:adobe_geticon.rb
title:Adobe Collab.getIcon() Buffer Overflow
file:metasploit-framework/modules/exploits/windows/fileformat/adobe_geticon.rb
</code></pre>


