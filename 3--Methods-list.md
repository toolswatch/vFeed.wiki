> Documentation version 0.7.0

> Applied to version 0.7.0 and above (until otherwise noted)

vFeed methods are invoked either by using the `vfeedcli.py` command line script or directly from your scripts or programs. From a simplicity perspective, the methods are categorized as following:

### CVE information 
* get_cve : basic CVE attributes (summary, published and modified dates)
* get_cpe : retrieve information related to security standard CPE (Common Platform Enumeration)
* get_cwe : retrieve information related to standard CWE  (Common Weakness Enumeration)
* get_capec : retrieve information related to standard CAPEC
* get_category : retrieve information about security lists  such as CWE 2011 Top 25 or OWASP Top 2010 to name a few
* get_wasc : retrieve information about WASC v2.0 Threat Classification

**CLI Usage:**
<pre><code> python vfeedcli.py -m get_cve CVE-2008-4250 </code></pre>

<pre><code> python vfeedcli.py -m get_cpe CVE-2008-4250 </code></pre>

**API Usage:**
<pre><code>from lib.core.methods import CveInfo
cve = "CVE-2014-0160"
info = CveInfo(cve).get_cve()
print info
</code></pre>

<pre><code>from lib.core.methods import CveInfo
cve = "CVE-2014-0160"
capec = CveInfo(cve).get_capec()
print capec
</code></pre>

<pre><code>from lib.core.methods import CveInfo
cve = "CVE-2014-0160"
wasc = CveInfo(cve).get_wasc()
print wasc
</code></pre>
### References
* get_refs : retrieve the list of references. References are those included with NVD XML.
* get_scip : retrieve the information related to the SCIP database (owned by scip.ch)
* get_osvdb : retrieve information related to OSVDB (Open Source Vulnerability DB)
* get_certvn : retrieve information related to advisories issued by the CERT-VN
* get_bid : retrieve information related to SecurityFocus Identifier
* get_iavm : retrieve information related to DISA/IAVM (Information Assurance Vulnerability Management) issued by DoD

**CLI Usage:**
<pre><code> python vfeedcli.py -m get_refs CVE-2008-4250 </code></pre>

**API Usage:**
<pre><code>from lib.core.methods.ref import CveRef
cve = "CVE-2014-0160"
ref = CveRef(cve).get_refs()
print ref
</code></pre>

<pre><code>from lib.core.methods.ref import CveRef
cve = "CVE-2014-0160"
iavm = CveRef(cve).get_iavm()
print iavm
</code></pre>

### Risk:
* get_severity : Calculate the risk related to a CVE in accordance with the CVSS scores.
* get_cvss : retrieve the information related to scores (exploit, impact) and the different CVSS vectors 

**CLI Usage:**
<pre><code> python vfeedcli.py -m get_severity CVE-2008-4250 </code></pre>

<pre><code> python vfeedcli.py -m get_cvss CVE-2008-4250 </code></pre>

**API Usage:**
<pre><code>from lib.core.methods.risk import CveRisk
cve = "CVE-2014-0160"
cvss = CveRisk(cve).get_cvss()
print cvss
</code></pre>

<pre><code>from lib.core.methods.risk import CveRisk
cve = "CVE-2014-0160"
severity = CveRisk(cve).get_severity()
print severity
</code></pre>

### Patchs:
* get_ms : enumerate the patches issued by Microsoft
* get_kb : enumerate the KB Bulletins issued by Microsoft
* get_aixapar : enumerate the AIXPAR patches ids issued by IBM
* get_redhat : enumerate the advisories or patches issued by Redhat
* get_suse ;  enumerate the advisories or patches issued by Suse
* get_debian :  enumerate the advisories or patches issued by Debian
* get_mandriva :  enumerate the advisories or patches issued by Mandriva
* get_cisco :  enumerate the advisories or patches issued by Cisco
* get_ubuntu :  enumerate the advisories or patches issued by Ubuntu
* get_gentoo :  enumerate the advisories or patches issued by Gentoo 
* get_fedora:  enumerate the advisories or patches issued by Fedora
* get_hp:  enumerate the advisories or patches issued by HP Hewlett Packard
* get_vmware:  enumerate the advisories or patches issued by VMware

**CLI Usage:**
<pre><code> python vfeedcli.py -m get_ms CVE-2008-4250 </code></pre>

**API Usage:**
<pre><code>from lib.core.methods.patches import CvePatches
cve = "CVE-2014-0160"
ms_patches = CvePatches(cve).get_ms()
print ms_patches
</code></pre>

### Assessment:
* get_oval : enumerate the OVAL ids that could be leveraged to check for the vulnerability reported by the CVE. The OVAL interpreter (oval.mitre.org) or any OVAL compliant tool can be used to do so
* get_nessus : retrieve the Nessus plugins ids with their script names. Nessus scanner  is used to scan for the identified vulnerability.
* get_openvas : retrieve the OpenVAS plugins ids with their script names. the OpenVAS scanner is used to scan for the identified vulnerability
* get_nmap : retrieve the Nmap NSE file name and category. the Nmap Port scanner is used to scan TCP/IP protocols and some vulnerabilities as well using the NSE engine.

**CLI Usage:**
<pre><code> python vfeedcli.py -m get_nessus CVE-2008-4250 </code></pre>

<pre><code> python vfeedcli.py -m get_oval CVE-2008-4250 </code></pre>

**API Usage:**
<pre><code>from lib.core.methods.scanners import CveScanners
cve = "CVE-2014-0160"
nessus = CveScanners(cve).get_nessus()
print nessus
</code></pre>

<pre><code>from lib.core.methods.scanners import CveScanners
cve = "CVE-2014-0160"
oval = CveScanners(cve).get_oval()
print oval
</code></pre>

### Exploitation:
* get_milw0rm : deprecated but entries still in the database for old times sake.
* get_edb : retrieve the exploit-db, the exploit file name and link. 
* get_saint : retrieve the exploit id and link from Saint Corporation. This is just informational since you have to get a commercial license for SaintExploit.
* get_msf : retrieve the appropriate information about the metasploit exploit or plugin.
* get_d2 : retrieve the information about the DSquare Elliot Web Exploitation Framework 

**CLI Usage:**
<pre><code> python vfeedcli.py -m get_msf CVE-2014-0160 </code></pre>

<pre><code> python vfeedcli.py -m get_edb CVE-2014-0160 </code></pre>

**API Usage:**
<pre><code>from lib.core.methods.exploit import CveExploit
cve = "CVE-2014-0160"
msf = CveExploit(cve).get_msf()
print msf
</code></pre>

<pre><code>from lib.core.methods.exploit import CveExploit
cve = "CVE-2014-0160"
edb = CveExploit(cve).get_edb()
print edb
</code></pre>

### JSON Export:
* json_dump : export to vFeed JSON format.

**CLI Usage:**
<pre><code> python vfeedcli.py -e json_dump CVE-2014-0160 </code></pre>

**API Usage:**
<pre><code>from lib.core.methods.json_dump import ExportJson
cve = "CVE-2014-0160"
export = ExportJson(cve).json_dump()
print export
</code></pre>

### Search:
* search : the search method offers the capability to ferret for CVE, CPE, CWE and OVAL occurrences.

**CLI Usage:**
<pre><code> python vfeedcli.py -s cpe cpe:/a:yokogawa </code></pre>

<pre><code> python vfeedcli.py -s cve CVE-2014-0160 </code></pre>

<pre><code> python vfeedcli.py -s cwe CWE-89 </code></pre>

<pre><code> python vfeedcli.py -s oval oval:org.mitre.oval:def:17538</code></pre>

<pre><code> python vfeedcli.py -s text "heartbleed" </code></pre>

**API Usage:**
<pre><code>from lib.core.search import Search
oval = "oval:org.mitre.oval:def:17538"
print(Search(oval).oval()))
</code></pre>

<pre><code>from lib.core.search import Search
cve = "CVE-2014-016"
print(Search(cve).cve())
</code></pre>

<pre><code>from lib.core.search import Search
cwe = "CWE-89"
print(Search(cwe).cwe())
</code></pre>

<pre><code>from lib.core.search import Search
cpe = "cpe:/a:yokogawa:"
print(Search(cpe).cpe())
</code></pre>

<pre><code>from lib.core.search import Search
txt = "default cred"
print(Search(txt).text())
</code></pre>

### Update:
* update: This method is deprecated. Since August 2016, [vFeed IO] (https://vfeed.io) The new established provider for Vulnerability and Threat Intelligence is distributing the database resource. 

You may need to [register] (https://vfeed.io/pricing/) with the appropriate Plan in order to download the database.

### Migrate:
* migrate: Migrating the vFeed Database from SQLite to MongoDB. The Mongo Database installation and set up is not part of this documentation. Please refer to the official [guide](https://docs.mongodb.org/manual/installation/).
Before starting ensure, your MongoDB is up and running. 

**CLI Usage:**
<pre><code> python vfeedcli.py --migrate </code></pre>

**API Usage:**
<pre><code>from lib.migration.mongo import Migrate
Migrate()
</code></pre>
### Listing all methods related with classes
===

Since the version 0.6.0, I added functions in the `utils.py` to list the available classes alongside their associated methods. Therefore, it is easy to enumerate the available methods using a new command line switch (--list).

**CLI Usage:**
<pre><code> python vfeedcli.py --list </code></pre>

<pre><code>Methods related to Class: CveExploit
        |--> get_d2
        |--> get_edb
        |--> get_milw0rm
        |--> get_msf
        |--> get_saint
Methods related to Class: CveInfo
        |--> get_capec
        |--> get_category
        |--> get_cpe
        |--> get_cve
        |--> get_cwe
Methods related to Class: CvePatches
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
Methods related to Class: CveRef
        |--> get_bid
        |--> get_certvn
        |--> get_iavm
        |--> get_osvdb
        |--> get_refs
        |--> get_scip
Methods related to Class: CveRisk
        |--> get_cvss
        |--> get_severity
Methods related to Class: CveRules
        |--> get_snort
        |--> get_suricata
Methods related to Class: CveScanners
        |--> get_nessus
        |--> get_nmap
        |--> get_openvas
        |--> get_oval
Methods related to Class: ExportJson
        |--> json_dump
</code></pre>

