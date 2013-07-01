> Documentation version 0.3

> Applied to version beta 0.3.6 and above (until otherwise noted)

vFeed project consists of a python library to either use as a module, called from your software, or directly from command line. In addition to the library, an SQLite database that stores different mapping tables is also provided.
Bear in mind that it is always possible to develop your own API in another language. At the time of this writing, the only available library is written in python. The reasons for this choice are various:

* Python is a quite easy to learn and I count on skilled developers and contributors to optimize and to extend the functionalities.
* Numerous security tools are developed in python or can easily import plugins in python. So it will be no hard task to implement the various methods that come with vFeedApi.
* Easily integrated with pentesting frameworks (Kali, BackTrack, Samurai,pwnpad ..). In fact, those Linux distrib got all the dependencies needed to make vFeed running without any issue.

The following sample scripts will highlight the way you should use vFeedApi library. For more information about the available methods and what results they return, please refer to [https://github.com/toolswatch/vFeed/wiki/vFeed-methods](vFeed Methods) . It discusses the requirements in detail.

With the version beta 0.3.x, 2 new classes are introduced:

* **vFeedInfo()**: consists of a set of methods returning information about vFeed project as well as version, update status, authors, license etc. At this time, few methods are implemented (get_version, get_owner). As this is not the main class to focus on, i will skip it for now. vFeedInfo is imported from [`vfeed\info.py`](https://github.com/toolswatch/vFeed/blob/master/vfeed/info.py)
* **vFeed(**): the flagship class of vFeed framework. With this latest release, It consists of average 15 methods each could be invoked separately. The total number of methods may increase very quickly. So keep an eye on documentation update and announcement. Anyway, the code source is self-explanatory and easy to read. vFeed is imported from [`vfeed\api.py`](https://github.com/toolswatch/vFeed/blob/master/vfeed/api.py)

### vFeed is working on the following platforms:
===
* MAC OS X 10.6 and above
* Microsoft Windows XP with portable python 2.7.5
* [Kali Linux](http://www.kali.org/)
* [BackTrack](http://www.backtrack-linux.org)
* [Ubuntu 12.04 LTS](http://www.ubuntu.com/‎)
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
[db_error] use the "vfeed_update.py" to retrieve a fresh copy of the database http://www.toolswatch.org/vfeed/
</code></pre>

You have either 2 ways to get a fresh copy of the vfeed.db
* **Automated**: Using the script`vfeed_update.py`. The updater will connect to the primary repository and download a compressed file (tar.gz). Do not interrupt the process. The database should be available unless an exception is raised. If so, consider opening a ticket and describe as detailed as possible the issue.
* **Manual**: Download the database manually from the primary location >> [http://www.toolswatch.org/vfeed/vfeed.db.tgz] (http://www.toolswatch.org/vfeed/vfeed.db.tgz). Extract it into the root directory of your vFeed package.


### Invoking as API
===
The `vFeedAPI_calls_1.py` demonstrates the ability to call a method, which will be querying the data from your own programs/scripts by importing the appropriate library. Let’s see how it operates through some examples.

##### Creating the instance

The following code shows how to create a vFeed class instance.

<pre><code>from vfeed import vFeed
cve_found_scanner= "CVE-2008-1447"
vfeed = vFeed(cve)
</code></pre>

For now and onward, the vfeed instance will be invoked with the appropriate method.

##### Calling checkCVE()
<pre><code>cveInfo = vfeed.checkCVE()
print 'description: ' , cveInfo['cveDescription']
print 'published date: ', cveInfo['publishedDate']
print 'modified date: ', cveInfo['modifiedDate']
</code></pre>

This method returns a dictionary with 3 keys : cveDescription, publishedDate and modifiedDate.

The result will look like

**description**:  The DNS protocol, as implemented in (1) BIND 8 and 9 before 9.5.0-P1, 9.4.2-P1, and 9.3.5-P1; (2) Microsoft DNS in Windows 2000 SP4, XP SP2 and SP3, and Server 2003 SP1 and SP2; and other implementations allow remote attackers to spoof DNS traffic via a birthday attack that uses in-bailiwick referrals to conduct cache poisoning against recursive resolvers, related to insufficient randomness of DNS transaction IDs and source ports, aka "DNS Insufficient Socket Entropy Vulnerability" or "the Kaminsky bug."

**published date**:  2008-07-08T19:41:00.000-04:00

**modified date**:  2013-05-14T22:39:33.470-04:00


##### Calling checkCVSS()
<pre><code>cvssScore = vfeed.checkCVSS()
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
[invoking] the checkREF() method 
</code></pre>

The sample code [`vFeedAPI_calls_1.py`] (https://github.com/toolswatch/vFeed/blob/master/vFeedAPI_calls_1.py) highlights how each method is called with the expected returned values.

> The returned values as dictionary should be deprecated with the next coming releases. Andres Riancho suggested in [ticket #13](https://github.com/toolswatch/vFeed/issues/13) the use of [easydict] (https://pypi.python.org/pypi/easydict)

### Command-line based 

vFeed is easily integrated with pentesting labs environment such as Kali, Watobo, Samurai or any OS/device with Python 2.7 such as pwnpad or beaglebone. For this reason, it could be invoked from a command-line. [`vFeedAPI_calls_2.py`] (https://github.com/toolswatch/vFeed/blob/master/vFeedAPI_calls_2.py) is available for this purpose. 

Just run the `vFeedAPI_calls_2.py` in your terminal (linux or windows) without any arguments. A simple help will quickly indicate the 2 arguments are mandatory.

<pre><code>-----------------------------------------------------------------------------
vFeed - Open Source Cross-linked and Aggregated Local Vulnerability Database
                                                          version beta 0.3.9
-----------------------------------------------------------------------------

[usage]: vFeedAPI_calls_2.py <API Method> <CVE id>

[info] available API methods:
checkCVE | checkREF | checkCPE | checkCVSS | checkCWE | checkCAPEC | checkCATEGORY
checkRISK | checkOVAL | checkNESSUS | checkEDB | checkSAINT | checkMSF 
checkMS | checkKB | checkAIXAPAR | checkREDHAT | checkSUSE | checkDEBIAN | checkMANDRIVA
exportXML (for exporting the vFeed XML file)
</code></pre>

* **Api Method** : basically these are the methods implemented within the [`vfeed\api.py`] (https://github.com/toolswatch/vFeed/blob/master/vfeed/api.py) which is the main class. The available methods to date are shown above (checkCVE ....exportXML)
* **CVE_id** : this is the [CVE] (http://cve.mitre.org/) which stands or **C**ommon **V**ulnerability **E**numeration identifier (ex: CVE-2013-2324)

##### Calling checkCVE() from command-line

<pre><code> python vFeedAPI_calls_2.py checkCVE CVE-2013-1347
</code></pre>

For this example, i called the method `checkCVE` to verify **CVE-2013-1347** basic information.

The result values should be: 

* [cve_description]: Microsoft Internet Explorer 8 does not properly handle objects in memory, which allows remote attackers to execute arbitrary code by accessing an object that (1) was not properly allocated or (2) is deleted, as exploited in the wild in May 2013.
* [cve_published]: 2013-05-05T07:07:00.527-04:00
* [cve_modified]: 2013-05-15T23:35:29.683-04:00

##### Calling checkRISK() from command-line

<pre><code>python vFeedAPI_calls_2.py checkRISK CVE-2013-1347

Severity: High
Top vulnerablity: False
PCI compliance: Failed
is Top alert: Insufficient Control Flow Management 
</code></pre>

##### Calling checkSAINT() from command-line

<pre><code> python vFeedAPI_calls_2.py checkSAINT CVE-2013-1347
</code></pre>
* [saintexploit_id]: exploit_info/ie_cgenericelement_memory_corruption
* [saintexploit_title]: Internet Explorer CGenericElement Object Use-after-free Vulnerability
* [saintexploit_file]: http://www.saintcorporation.com/cgi-bin/exploit_info/ie_cgenericelement_memory_corruption
* [stats] 1 SaintExploit id(s)

##### Calling checkMSF() from command-line

<pre><code> python vFeedAPI_calls_2.py checkMSF CVE-2013-1347
</code></pre>

* [msf_id]: ie_cgenericelement_uaf.rb
* [msf_title]: MS13-038 Microsoft Internet Explorer CGenericElement Object Use-After-Free Vulnerability
* [msf_file]: metasploit-framework/modules/exploits/windows/browser/ie_cgenericelement_uaf.rb
* [stats] 1 MSF Exploit id(s)

##### Exporting to vFeed XML format

<pre><code> python vFeedAPI_calls_2.py exportXML CVE-2013-1347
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


 


 
