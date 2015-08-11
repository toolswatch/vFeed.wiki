> Documentation version 0.6

> Applied to version 0.6.0 and above (until otherwise noted)

vFeed methods are invoked either by using the `vfeedcli.py` command line script or directly from your scripts or programs. From a simplicity perspective, the methods are categorized as following:

### CVE information 
* get_cve : basic CVE attributes (summary, published and modified dates)
* get_cpe : retrieve information related to security standard CPE (Common Platform Enumeration)
* get_cwe : retrieve information related to standard CWE  (Common Weakness Enumeration)
* get_capec : retrieve information related to standard CAPEC
* get_category : retrieve information about security lists  such as CWE 2011 Top 25 or OWASP Top 2010 to name a few

### References
* get_refs : retrieve the list of references. References are those included with NVD XML.
* get_scip : retrieve the information related to the SCIP database (owned by scip.ch)
* get_osvdb : retrieve information related to OSVDB (Open Source Vulnerability DB)
* get_certvn : retrieve information related to advisories issued by the CERT-VN
* get_bid : retrieve information related to SecurityFocus Identifier
* get_iavm : retrieve information related to DISA/IAVM (Information Assurance Vulnerability Management) issued by DoD

### Risk:
* get_severity : Calculate the risk related to a CVE in accordance with the CVSS scores.
* get_cvss : retrieve the information related to scores (exploit, impact) and the different CVSS vectors 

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

### Assessment:
* get_oval : enumerate the OVAL ids that could be leveraged to check for the vulnerability reported by the CVE. The OVAL interpreter (oval.mitre.org) or any OVAL compliant tool can be used to do so
* get_nessus : retrieve the Nessus plugins ids with their script names. Nessus scanner  is used to scan for the identified vulnerability.
* get_openvas : retrieve the OpenVAS plugins ids with their script names. the OpenVAS scanner is used to scan for the identified vulnerability
* get_nmap : retrieve the Nmap NSE file name and category. the Nmap Port scanner is used to scan TCP/IP protocols and some vulnerabilities as well using the NSE engine.

### Exploitation:
* get_milw0rm : deprecated but entries still in the database for old times sake.
* get_edb : retrieve the exploit-db, the exploit file name and link. 
* get_saint : retrieve the exploit id and link from Saint Corporation. This is just informational since you have to get a commercial license for SaintExploit.
* get_msf : retrieve the appropriate information about the metasploit exploit or plugin.
* get_d2 : retrieve the information about the DSquare Elliot Web Exploitation Framework 

### XML Export:
* xml_json : export to vFeed XML format.

### JSON Export:
* json_dump : export to vFeed JSON format.

### Search:
* search : the search method offers the capability to ferret for CVE, CPE, CWE and OVAL occurrences.

### Update:
* update: Update the vFeed.db cross linked vulnerability database 

### Main Syntax for invoking the methods
===

Here is the main syntax and steps for invoking vfeed within your scripts.

(1) from vfeed import vFeed

(2)  vfeed = vFeed(myCVE)

(3) getFunc = vfeed.get_function()

1. importing the class vFeed with all methods
1. create an instance of the vFeed. The instance accepts the CVE-id as parameter. And it's mandatory
1. call the method you need where function() is cve(), cpe(), cwe() etc  …

**get_cve() :** used to get the basic CVE information such as description, published and modified date. It accepts 3 keys : summary, published and modified. 

It should be invoked as following cve_info = vfeed.get_cve(). Enumerating the basic CVE attributes is done as following :

* print ' CVE summary: ', cve_info['summary']
* print ' CVE Published date: ', cve_info['published']
* print ' CVE Modified date: ', cve_info['modified']

or store the values you need for further use

my_cve_modified =  cve_info['modified']

**get_cpe() :** used to get the basic CVE information such as description, published and modified date. It accepts 3 keys : summary, published and modified. 

**get_cvss() :** returns the CVSS v2.0 scores with vectors such AV, AC etc. In order to call it correctly, you should use the appropriate keys.

cvss_score = vfeed.get_cvss()

* print '[cvss_base]:', cvss_score['base']
* print '[cvss_impact]:', cvss_score['impact']
* print '[cvss_exploit]:', cvss_score['exploit']
* print '[AV (access vector)]:', cvss_score['access_vector']
* print '[AC (access complexity)]:', cvss_score['access_complexity']
* print '[Au (authentication)]:', cvss_score['authentication']    
* print '[C (confidentiality impact)]:', cvss_score['confidentiality_impact']     
* print '[I (integrity impact)]:', cvss_score['integrity_impact']     
* print '[A (availability impact)]:', cvss_score['availability_impact']

**get_refs() :** returns the references sources and links. 2 keys accepted "id" and "link". There is a small trick you need to care of. References could be many so you need to loop into the length of the returned dictionary. This is done as following. 

cve_refs = vfeed.get_refs()
<pre><code>for i in range(0, len(cve_refs)):
      print 'The reference source :', cve_refs[i]['id']
      print ' The reference Link', cve_refs[i]['link']
</code></pre>

For invoking the other methods, just check the main vfeed command-line interface [`vfeeclid.py`](https://github.com/toolswatch/vFeed/blob/master/vfeedcli.py). The code is self-explanatory.
