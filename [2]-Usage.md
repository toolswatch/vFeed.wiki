> Documentation version 0.2

> Applied to version b 0.3 and above (until otherwise noted)

vFeed project consists of a python library to either use as a module, called from your software, or directly from command line. In addition to the library, an SQLite database that stores different mapping tables is also provided.
Bear in mind that it is always possible to develop your own API in another language. At the time of this writing, the only available library is written in python. The reasons for this choice are various:

* Python is a quite easy to learn and I count on skilled developers and contributors to optimize and to extend the functionalities.
* Numerous security tools are developed in python or can easily import plugins in python. So it will be no hard task to implement the various methods that come with vFeedApi.
* Easily integrated with pentesting frameworks (Kali, BackTrack, Samurai,pwnpad ..). In fact, those Linux distrib got all the dependencies needed to make vFeed running without any issue.

The following sample scripts will highlight the way you should use vFeedApi library. For more information about the available methods and what results they return, please refer to [https://github.com/toolswatch/vFeed/wiki/vFeed-methods](vFeed Methods) . It discusses the requirements in detail.

With the version beta 0.3, 2 new classes are introduced:

* **vFeedInfo()**: consists of a set of methods returning information about vFeed project as well as version, update status, authors, license etc. At this time, few methods are implemented (get_version, get_owner). As this is not the main class to focus on, i will skip it for now.
* **vFeed(**): the flagship class of vFeed framework. With this latest release, It consists of average 15 methods each could be invoked separately. The total number of methods may increase very quickly. So keep an eye on documentation update and announcement. Anyway, the code source is self-explanatory and easy to read.

### vFeed is tested/working on the following platforms:
===
* MAC OS X 10.6 and above
* [Kali Linux](http://www.kali.org/)
* [BackTrack](http://www.backtrack-linux.org)
* [Ubuntu 12.04 LTS](http://www.ubuntu.com/‎)
* [PwnPad official ](http://pwnieexpress.com/products/pwnpad) and [Pwnpad Community] (http://www.toolswatch.org/2013/05/installing-my-own-pwnpad-community-for-fun-and-for-less-than-300/)

> Nota: if you have succeeded to make vFeed running without trouble in other OS than the listed above, please let me know at `hacker at toolswatch dot org`

### Invoking as API
===
The `vFeedAPI_calls_1.py` demonstrates the ability to call a method, which will be querying the data from your own programs/scripts by importing the appropriate library. Let’s see how it operates through some examples.

##### Creating the instance

The following code shows how to create a vFeed class instance.

<pre><code>from lib import vFeedApi
cve_found_scanner= "CVE-2008-1447"
vfeed = vFeedApi.vFeed(cve)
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


( IN PROGRESS ) ..  

### Command-line base

( IN PROGRESS ) .. 
===
