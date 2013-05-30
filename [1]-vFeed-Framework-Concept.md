### Introduction
===
vFeed framework is an open source naming scheme concept that provides extra structured detailed third-party references and technical characteristics for a CVE entry through an extensible XML schema.

It also improves the reliability of CVEs by providing a flexible and comprehensive vocabulary for describing the relationship with other security references and standards.

### Benefits and examples of use
===
vFeed utilizes XML-based format output to describe vulnerabilities, it can be leveraged as input by various security tools / researchers as part of their vulnerability description. In fact, the standard syntax is very easy to interprete by humans, systems and even aliens.

Similarly, any vendor/standard/tool that crosslinks its ID reference with CVEs could be integrated within the vFeed framework and expand the vulnerability description.

* Easily integrated within security labs and other pentesting frameworks (Kali, BackTrack, Samurai...)
* Easily invoked as API/Method calls from your software or scripts or command-. 2 proof of concepts python are provided for this purpose.
* Simplify the extraction of related CVE attributes
* Help researchers to conduct survey on vulnerabilities (tracking vulnerabilities trends about a specific CPE)
* Help penetration testers to analyze CVEs and gather extra information to help shape avenues to exploit vulnerabilities.
* Assist security auditors to report accurate information about findings. vFeed could be a good approach to describe a vulnerability with attributes based on standards and third-party references(eg:vendors or companies involved into standarization effort)

### Key Features
===
* Built using open source technologies
* Fully downloadable SQLite local vulnerability database 
* Structured and flexible XML-based schema to describe vulnerabilities
* Based on major open standards CVE, CPE, CWE, CVSS..
* Support correlation with 3rd party security references (CVSS, OSVDB, OVAL…)
* Extended to support correlation with security assessment and patch vendors (Nessus, Exploit-DB, Redhat, Microsoft..)
* Simple & ready-to-use Python module with more than 15 methods