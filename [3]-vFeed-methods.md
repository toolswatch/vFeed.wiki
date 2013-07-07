> (IN PROGRESS)
> Thinking to change methods names from checkXXX to get_XXX or get_xxx : get_cve, get_msf, get_cvss

vFeed comes with a bunch of methods that could be invoked separately or automatically by the `exportXML()` function.

Here is the latest list of supported methods :

* checkCVE : returns information about CVE as description, date released and modified
* checkCVSS : returns CVSS v2.0 scoring and vectors
* checkREF : returns references links 
* checkCWE : returns CWE (Common Weakness Enumeration) IDs
* checkCAPEC : returns the CAPEC (Common Attack Pattern Enumeration and Classification) IDs and links. 
* checkCATEGORY
* checkCPE
* checkOVAL
* checkNESSUS
* checkEDB
* checkSAINT
* checkMSF
* checkMS
* checkKB
* checkAIXAPAR
* checkREDHAT
* checkDEBIAN
* checkMANDRIVA
* checkRISK
* exportXML

### Informational methods

Those are used to retrieve information about a vulnerability (literally a CVE). 

* checkCVE : returns information about CVE as description, date released and modified
* checkREF : returns references links 
* checkCPE : returns the Common Platform Enumeration IDs 


