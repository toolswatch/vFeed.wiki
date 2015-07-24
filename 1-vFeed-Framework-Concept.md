### Introduction
===
vFeed framework is an open source naming scheme concept that provides extra structured detailed third-party references and technical characteristics for a CVE entry through an extensible XML schema.

It also improves the reliability of CVEs by providing a flexible and comprehensive vocabulary for describing the relationship with other security references and standards.

### Benefits and examples of use
===
vFeed utilizes XML-based format output to describe vulnerabilities, it can be leveraged as input by various security tools / researchers as part of their vulnerability description. In fact, the standard syntax is very easy to interprete by humans, systems and even aliens.

Similarly, any vendor/standard/tool that crosslinks its ID reference with CVEs could be integrated within the vFeed framework and expand the vulnerability description.

* Easily integrated within security labs and other pentesting frameworks (Kali, BackTrack, Samurai...)
* Easily invoked as API/Method calls from your software or scripts or command-. A proof of concept python is provided for this purpose.
* Simplify the extraction of related CVE attributes
* Help researchers to conduct survey on vulnerabilities (tracking vulnerabilities trends about a specific CPE)
* Help penetration testers to analyze CVEs and gather extra information to help shape avenues to exploit vulnerabilities.
* Assist security auditors to report accurate information about findings. vFeed could be a good approach to describe a vulnerability with attributes based on standards and third-party references(eg:vendors or companies involved into standarization effort)

### Key Features
===
* Built using open source technologies
* Fully downloadable SQLite local vulnerability database 
* Structured and flexible XML-based schema to describe vulnerabilities
* Based on major open standards CVE, CPE, CWE, CAPEC ...
* Support correlation with 3rd party security references (IAVA, OSVDB, OVAL…)
* Extended to support correlation with security assessment and patch vendors (Nessus, Metasploit, Exploit-DB, Redhat, Microsoft..)
* Simple & ready-to-use Python module with more than 30 methods

### vFeed supported Security standards & third-party references
===
The following documentation is not guide to learn security standards. As a result, a minimal knowledge about standards is highly required.

- Security standards
   * CVE [Common Vulnerabilities and Exposures](http://cve.mitre.org)
   * CWE [Common Weakness Enumeration](http://cwe.mitre.org)
   * CPE [Common Platform Enumeration](http://cpe.mitre.org) 
   * OVAL [Open Vulnerability and Assessment Language](http://oval.mitre.org) 
   * CAPEC [Common Attack Pattern Enumeration and Classification](http://capec.mitre.org) 
   * CVSS [Common Vulnerability Scoring System](http://www.first.org/cvss) 
* Vulnerability Assessment & Exploitation IDs 
   * OVAL IDs (available)
   * Nessus IDs (available)
   * Metasploit Exploits and Plugins (available)
   * Exploit Database IDs (partially available)
   * Milw0rm IDs (available)
   * Saint Corporation Exploits IDs (available)
   * OpenVAS IDs (available)
* Vendors Security Alerts 
   * Microsoft MS (available)
   * Microsoft KB (available)
   * Suse (available)
   * IBM AIX APARs (available)
   * Debian (available)
   * BID - SecurityFocus (available)
   * Mandriva (available)
   * Redhat (available with support of Redhat OVAL ids)
   * Cisco (available)
   * Sun (in progress)
   * Gentoo (available)   
   * HP (available)
   * VMware (available)
   * Ubuntu (available)
   * Debian (available)
   * Fedora (available)
   * Apple (in progress)
   * And many other surprises to be announced in time.

### vFeed XML-based exportable output
===
The XML-based output is the flagship and the "raison d'être" of the vFeed project. The vocabulary syntax is easy to understand by human & systems.

Here is a vFeed XML sample output of [CVE-2008-1447] (http://www.toolswatch.org/vfeed/CVE_2008_1447.xml)

### vFeed JSON-based exportable output
===
vFeed API since version 0.6 has the ability to export data into JSON output format. It makes the information more easier to be integrated and exploited by other tools. 

Here is a vFeed JSON sample output of [CVE-2014-0160] (http://www.toolswatch.org/vfeed/CVE_2014_0160.json)

### vFeed Open Vulnerability and Assessment Language (OVAL) Adoption Statement
===
![](http://oval.mitre.org/images/masthead-2014.jpg)

Open Vulnerability and Assessment Language (OVAL®) is an international, information security, community effort to promote open and publicly available security content, and to standardize the transfer of this information across the entire spectrum of security tools and services. OVAL includes a language used to encode system details, and an assortment of content repositories held throughout the community. The language standardizes the three main steps of the assessment process: representing configuration information of systems for testing; analyzing the system for the presence of the specified machine state (vulnerability, configuration, patch state, etc.); and reporting the results of this assessment. The repositories are collections of publicly available and open content that utilize the language.

vFeed is declared to Mitre Organization to comply with the OVAL adoption program ( https://oval.mitre.org/adoption/ ) as part of its correlation and aggregation capability. As a result, vFeed consumes the OVAL XML definitions, extract and map variables to expand the CVEs metadata. 


### vFeed Common Vulnerabilities and Exposures (CVE) Compatibility Statement
===
![](http://cve.mitre.org/compatible/questionnaires/certificates/166.jpg)

The vFeed.db Aggregated Vulnerability Database Community relies solely on CVE Identifiers to allow researchers and users to cross link vulnerabilities with different vulnerability databases and third party references. Each vulnerability in the database will contain a CVE Identifier alongside other attributes collected and aggregated to offer more accurancy and extensibility. 
The CVE number will be displayed within the vFeed XML proprietary format or by leveraging the multiple methods and functions built-in with the vFeed API wrapper.

vFeed is declared to Mitre Organization to comply with the following requirements:

   * CVE SEARCHABLE - vFeed implements methods to search for CVEs and CPEs. Refer to our Wiki documentation and blog posts.
   * CVE OUTPUT - vFeed implements methods to export information to XML readable and easily integrable format.
   * MAPPING - vFeed provides a mapping relative to a specific version of CVE. It even went beyond by mapping extra information such as 3rd party patches, exploitability, defense and scanning scripts from different internet sources.
   * DOCUMENTATION - vFeed documentation includes a description of CVE, CVE compatibility, and the details of how its customers can use the CVE-related functionality of its product or service.

The Common Vulnerabilities and Exposures (CVE®) is a dictionary of common names (i.e., CVE Identifiers) for publicly known information security vulnerabilities. CVE’s common identifiers make it easier to share data across separate network security databases and tools, and provide a baseline for evaluating the coverage of an organization’s security tools. For further information see: https://cve.mitre.org/about

The Common Vulnerabilities and Exposures (CVE®) Compatibility Program (https://cve.mitre.org/compatible/) provides for a tool, service, Web site, database, or advisory / alert that uses CVE identifiers in a way that allows it to cross-link with other repositories that use CVE identifiers to be reviewed and registered as "CVE-Compatible."