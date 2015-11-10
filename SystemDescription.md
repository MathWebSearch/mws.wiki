**MathWebSearch** is a complete system capable of crawling, indexing and searching mathematical data. The components are implemented using POSIX-compliant C/C++ and a few third party libraries. 

The main structure of the system is presented below:

![Structure of the new system (MWS-0.4)](https://github.com/KWARC/mws/blob/master/doc/images/structure-2011-06.jpg)

The crawler system (crawler) indexes ​[MathML](http://www.w3.org/Math/)-rich websites and produces [MWS Harvests](https://github.com/KWARC/mws/wiki/MWS-Harvests), based on the Content-enabled m:math nodes it finds. The [MWS Harvests](https://github.com/KWARC/mws/wiki/MWS-Harvests) are fed into the core which parses them and updates two indexes

* a fast substitution-based tree for the Mathematical structure

​[BTree](http://www.wikiwand.com/en/B-tree) database for the additional information (like URIs+XPaths).