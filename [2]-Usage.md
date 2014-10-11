> Documentation version 0.5.0

> Applied to version beta 0.5.0  and above (until otherwise noted)

vFeed project consists of a python library to either use as a module, called from your software, or directly from command line. In addition to the library, an SQLite database that stores different mapping tables is also provided.
Bear in mind that it is always possible to develop your own API in another language. At the time of this writing, the only available library is written in python. The reasons for this choice are various:

* Python is a quite easy to learn and I count on skilled developers and contributors to optimize and to extend the functionalities.
* Numerous security tools are developed in python or can easily import plugins in python. So it will be no hard task to implement the various methods that come with vFeedApi.
* Easily integrated with pentesting frameworks (Kali, BackTrack, Samurai,pwnpad ..). In fact, those Linux distrib got all the dependencies needed to make vFeed running without any issue.

The following sample scripts will highlight the way you should use vFeedApi library. For more information about the available methods and what results they return, please refer to [https://github.com/toolswatch/vFeed/wiki/vFeed-methods](vFeed Methods) . It discusses the requirements in detail.

With the version beta 0.3.x, 2 new classes are introduced:

* **vFeedInfo()**: consists of a set of methods returning information about vFeed project as well as version, update status, authors, license etc. At this time, few methods are implemented (get_version, get_owner). As this is not the main class to focus on, i will skip it for now. vFeedInfo is imported from [`vfeed\info.py`](https://github.com/toolswatch/vFeed/blob/master/vfeed/info.py)
* **vFeed(**): The class used to interact with methods. It consists of average 30 methods each could be invoked separately. The total number of methods may increase very quickly. So keep an eye on documentation update and announcement. Anyway, the code source is self-explanatory and easy to read. vFeed is imported from [`vfeed\api.py`](https://github.com/toolswatch/vFeed/blob/master/vfeed/api.py)
* **vFeedXML(**): the flagship class for generating th vFeed XML format. It has been introduced with version 0.4.0. Read the code here [`vfeed\exportxml.py`](https://github.com/toolswatch/vFeed/blob/master/vfeed/exportxml.py)
* **vFeedUpdate(**): Now updating the vulnerability database vFeed.db is no more using the script `vfeed_update.py`. In fact, the script was refactored as a class [`vfeed\update.py`](https://github.com/toolswatch/vFeed/blob/master/vfeed/update.py). It has been introduced with the version 0.4.7 

With the versions beta 0.4.8 and 0.5.0, 2 additional classes are introduced:
* **vFeedStats()**: consists of a set of 2 methods returning statistics about the vfeed.db: `get_stats` and `get_latest`. The main purpose of the latter methods is to enumerate information about the total references (CVEs, CWEs, Patches, scripts..) and give list of the latest CVEs. 
* **vFeedSearch()**: This is the first attempt to introduce a search capability in vFeed. For now, this class handles CVE and CPE. It is imported from [`vfeed\search.py`]. This class may evolve later to give birth to a more sophisticated CPE class (as the api.py for CVEs). 

### vFeed is reported working on the following platforms:
===
* MAC OS X 10.6 and above
* Microsoft all versions with portable python 2.7.5
* [Kali Linux](http://www.kali.org/)
* [BackTrack](http://www.backtrack-linux.org)
* [Ubuntu 12.04 LTS](http://www.ubuntu.com/‎)
* [The ArchAssault penetration testing distribution] (https://archassault.org/packages/archassault/any/vfeed-git/)
* [PwnPad official ](http://pwnieexpress.com/products/pwnpad) and [Pwnpad Community] (http://www.toolswatch.org/2013/05/installing-my-own-pwnpad-community-for-fun-and-for-less-than-300/)

> Nota: if you have succeeded to make vFeed running without trouble in other OS than the listed above, please let me know at `hacker at toolswatch dot org` or open ticket (use enhancement label)

### Installation

Installing vFeed could be easily achieved using git commands.

`git clone https://github.com/toolswatch/vFeed.git`

**or**

downloading a zipped version of the master repository from this location >> [https://github.com/toolswatch/vFeed/archive/master.zip](https://github.com/toolswatch/vFeed/archive/master.zip)

### Prerequisites

As explained above, vFeed consists of python libraries and a SQLite database (vfeed.db) that stores the multiple mapping tables with associated data. Therefore, the database is a mandatory masterpiece of the vFeed concept.

First time, after downloading the vFeed code source, invoking the methods by any means (see below) will raise the following error:

<pre><code>[error] vfeed.db is missing.
[db_error] use "./vfeedcli.py update" to retrieve a fresh copy of the database http://www.toolswatch.org/vfeed/
</code></pre>

You have either 2 ways to get a fresh copy of the vfeed.db
* **Automated**: Using the method`python vfeedcli.py update`. It will connect to the primary repository and download a compressed file (tar.gz). Do not interrupt the process. The database should be available unless an exception is raised. If so, consider opening a ticket and describe as detailed as possible the issue.
* **Manual**: Download the database manually from the primary location >> [http://www.toolswatch.org/vfeed/vfeed.db.tgz] (http://www.toolswatch.org/vfeed/vfeed.db.tgz). Extract it into the root directory of your vFeed package.


### Invoking as API
===
The `vfeed_calls_samples.py` demonstrates the ability to call a method, which will be querying the data from your own programs/scripts by importing the appropriate library. Let’s see how it operates through some examples.

##### Creating the instance

The following code shows how to create a vFeed class instance.

<pre><code>from vfeed import vFeed
cve_found_scanner= "CVE-2008-1447"
vfeed = vFeed(cve)
</code></pre>

For now and onward, the vfeed instance will be invoked with the appropriate method.

##### Calling get_cve()
<pre><code>cveInfo = vfeed.get_cve()
print 'description: ' , cveInfo['summary']
print 'published date: ', cveInfo['published']
print 'modified date: ', cveInfo['modified']
</code></pre>

This method returns a dictionary with 3 keys: summary, published and modified.

The result will look like

**description**:  The DNS protocol, as implemented in (1) BIND 8 and 9 before 9.5.0-P1, 9.4.2-P1, and 9.3.5-P1; (2) Microsoft DNS in Windows 2000 SP4, XP SP2 and SP3, and Server 2003 SP1 and SP2; and other implementations allow remote attackers to spoof DNS traffic via a birthday attack that uses in-bailiwick referrals to conduct cache poisoning against recursive resolvers, related to insufficient randomness of DNS transaction IDs and source ports, aka "DNS Insufficient Socket Entropy Vulnerability" or "the Kaminsky bug."

**published date**:  2008-07-08T19:41:00.000-04:00

**modified date**:  2013-05-14T22:39:33.470-04:00


##### Calling get_cvss()
<pre><code>cvssScore = vfeed.get_cvss()
if cvssScore:
    print 'base score:', cvssScore['base']
    print 'impact score:', cvssScore['impact']
    print 'exploit score:', cvssScore['exploit']
    print 'AV (access vector):', cvssScore['access_vector']
    print 'AC (access complexity):', cvssScore['access_complexity']
    print 'Au (authentication):', cvssScore['authentication']
    print 'C (confidentiality impact):', cvssScore['confidentiality_impact']
    print 'I (integrity impact):', cvssScore['integrity_impact']
    print 'A (availability impact):', cvssScore['availability_impact']
</code></pre>

This method returns a dictionary with 9 keys : base, impact, exploit and vectors (access_vector, access_complexity, authentication, confidentiality_impact, integrity_impact and availability_impact). 

The results should look like (the following info are related to CVE-2013-3661)

<pre><code>base score: 4.9
impact score: 6.9
exploit score: 3.9
AV (access vector): local
AC (access complexity): low
Au (authentication): none
C (confidentiality impact): none
I (integrity impact): none
A (availability impact): complete 
</code></pre>

The sample code [`vfeed_calls_samples.py`] (https://github.com/toolswatch/vFeed/blob/master/vfeed_calls_samples.py) highlights how each method is called with the expected returned values.

##### Exporting XML with export()

First, you have to create a new instance as the export function is now a separate class.

The following code shows how to create a vFeedXML() class instance.

<pre><code>from vfeed import vFeed
cve_found_scanner= "CVE-2008-1447"
vfeed = vFeedXML(cve_found_scanner)
vfeed.export()
</code></pre>

You should then have a file called `CVE_2008_1447.xml`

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

_One more thing, you need to be familiar with the CPE (Common Platform Enumeration) syntaxes. If you are not, it's never late to learn something new. Point your browser to CPE Mitre website (http://cpe.mitre.org/specification/#naming).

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

<pre><code> [msf_id]: telnet_ruggedcom.rb
[msf_title]: RuggedCom Telnet Password Generator
[msf_file]: metasploit-framework/modules/auxiliary/scanner/telnet/telnet_ruggedcom.rb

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

Let's target the `cpe:/a:adobe:acrobat:8.1.2` and the CVE-2008-2992 and CVE-2009-0927 look file since both have metasploit exploits. Leveraging the vFeed methods `get_cve` and `get_msf`, you'll learn that they are suitable to craft a malicious pdf.
 
<pre><code> python vfeecli get_cve CVE-2008-2992

[cve_description]: Stack-based buffer overflow in Adobe Acrobat and Reader 8.1.2 and earlier allows remote attackers to execute arbitrary code via a PDF file that calls the util.printf JavaScript function with a crafted format string argument, a related issue to CVE-2008-1104.
[cve_published]: 2008-11-04T13:29:47.667-05:00
[cve_modified]: 2013-08-27T02:03:01.633-04:00

python vfeedcli.py get_msf CVE-2008-2992
 ------- 
[msf_id]: adobe_utilprintf.rb
[msf_title]: Adobe util.printf() Buffer Overflow
[msf_file]: metasploit-framework/modules/exploits/windows/fileformat/adobe_utilprintf.rb

[stats] 1 Metasploit Exploits/Plugins
 
python vfeedcli.py get_msf CVE-2009-0927
 ------- 
[msf_id]: adobe_geticon.rb
[msf_title]: Adobe Collab.getIcon() Buffer Overflow
[msf_file]: metasploit-framework/modules/exploits/windows/fileformat/adobe_geticon.rb

[stats] 1 Metasploit Exploits/Plugins
</code></pre>


