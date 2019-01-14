# GlobaLeaks's Developer Documentation
[GlobaLeaks](https://www.globaleaks.org) is an open-source, free software intended to enable secure and anonymous whistleblowing initiatives developed by the [Hermes Center for Transparency and Digital Human Rights](https://www.hermescenter.org).

The following sections form the GlobaLeaks's Developer Documentation.

For the user manual refer to the [GlobaLeaks's User Manual](https://docs.globaleaks.org/).

## Software Security
The security and anonymity features built into GlobaLeaks:

* [Threat Model](https://docs.google.com/document/d/1niYFyEar1FUmStC03OidYAIfVJf18ErUFwSWCmWBhcA/pub) - an overview of GlobaLeaks with regards to security considerations.
* [Application Security Design and Details](https://docs.google.com/document/d/1SMSiAry7x5XY9nY8GAejJD75NWg7bp7M1PwXSiwy62U/pub)
* [Operating System Security](https://github.com/globaleaks/GlobaLeaks/wiki/Operating-system-security) - protective features applied by GlobaLeaks.
* [Encryption](https://github.com/globaleaks/GlobaLeaks/wiki/Encryption) - protect of data in GlobaLeaks
* [Penetration Tests](https://github.com/globaleaks/GlobaLeaks/wiki/Penetration-Tests) - all PT and Security Audits performed against GlobaLeaks
* [Security Awareness](https://github.com/globaleaks/GlobaLeaks/wiki/Security-Awareness) - Tips and privacy warnings in the user interface

## Software Development
Consult first the [Glossary](https://globaleaks.readthedocs.io/en/latest/Glossary.html) and familiarise yourself with the terms used.
For a general understanding of the project, you can read the [GlobaLeaks Project Plan](https://docs.google.com/document/d/1vJDGwebP8GOavZ6EniAnKeAwBBc6lHkMJ-ux1AHxCc8/pub).
A deeper understanding of GlobaLeaks' architecture can be attained by reading [Architecture Document](https://github.com/globaleaks/GlobaLeaks/wiki/Architecture).

For Italian Audience, an article to the Rules that Public Agencies must follows to modify GlobaLeaks and redistribuite the modification: [Regole di Riuso a cui devono attenersi le Pubbliche Amministrazioni che modificano il software di Whistleblowing GlobaLeaks](https://www.globaleaks.org/it/anticorruzione/regole-di-riuso-a-cui-devono-attenersi-le-pubbliche-amministrazioni-che-modificano-il-software-di-whistleblowing-globaleaks/)

### Software Development Guidelines
If you plan to contribute to the development of GlobaLeaks, the following setup and style guides is suggested reading:

- [How to setup a GlobaLeaks development environment](https://github.com/globaleaks/GlobaLeaks/wiki/setting-up-globaleaks-development-environment)
- [Code styles guidelines for Backend development](https://github.com/globaleaks/GlobaLeaks/wiki/code-style-guidelines-for-globaleaks-backend-development)
- [Code styles guidelines for Client development](https://github.com/globaleaks/GlobaLeaks/wiki/code-style-guidelines-for-globaleaks-client-development)

### Software Internationalization
An effort in coordination with the [Localization Lab](http://www.localizationlab.org) to localize GlobaLeaks in [more than 20 languages](https://www.transifex.com/projects/p/globaleaks/) is ongoing.

To read more about how translation works and how you can help, visit the [Localization Lab's translator guide](http://www.localizationlab.org/guide).

### Unit-Testing
The GlobaLeaks codebase is continuously and comprehensively unit tested thanks to both [Travis CI](https://travis-ci.org/), [Coveralls](https://coveralls.io/), and [Codacy](https://codacy.com).


#### Build Status
| Branch | Build status | Browser compatibility |
| :---: | :---: | :---: |
| [master](https://github.com/globaleaks/GlobaLeaks/tree/master) | [![Build Status](https://travis-ci.org/globaleaks/GlobaLeaks.svg?branch=master)](https://travis-ci.org/globaleaks/GlobaLeaks) | [![Browser Status](https://badges.herokuapp.com/sauce/globaleaks?tag=master&labels=none)](https://saucelabs.com/u/globaleaks)
| [devel](https://github.com/globaleaks/GlobaLeaks/tree/devel) | [![Build Status](https://travis-ci.org/globaleaks/GlobaLeaks.svg?branch=devel)](https://travis-ci.org/globaleaks/GlobaLeaks) | [![Browser Status](https://badges.herokuapp.com/sauce/globaleaks?tag=devel&labels=none)](https://saucelabs.com/u/globaleaks)

### Code quality:
| Branch | Codacy | Coveralls |
| :---: | :---: | :---: |
| [master](https://github.com/globaleaks/GlobaLeaks/tree/master) | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/829f1847c5794c758e17d6e939cb76f0?branch=master)](https://www.codacy.com/app/GlobaLeaks/GlobaLeaks) | [![Coverage Status](https://coveralls.io/repos/globaleaks/GlobaLeaks/badge.svg?branch=master)](https://coveralls.io/r/globaleaks/GlobaLeaks?branch=master)
| [devel](https://github.com/globaleaks/GlobaLeaks/tree/master) | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/829f1847c5794c758e17d6e939cb76f0?branch=master)](https://www.codacy.com/app/GlobaLeaks/GlobaLeaks) | [![Coverage Status](https://coveralls.io/repos/globaleaks/GlobaLeaks/badge.svg?branch=devel)](https://coveralls.io/r/globaleaks/GlobaLeaks?branch=devel)

### Release Procedure 
The [[Release Procedure]] outlines preparation and publishing of new versions of GlobaLeaks.

### Releases Archive
GlobaLeaks releases are archived in our official deb repository: [deb.globaleaks.org](https://deb.globaleaks.org/)

## Software License

GlobaLeaks is free software released under the [GNU Affero General Public License v3](https://github.com/globaleaks/GlobaLeaks/blob/master/LICENSE).

GlobaLeaks makes use of a plethora of other free software projects. For a list of software used in GlobaLeaks refer to the [[Technology Selection]].

## Project Reporting

### Open Technology Fund Project
This page [following page](https://github.com/globaleaks/GlobaLeaks/wiki/Reports-for-the-OTF-Project) lists the monthly reports concerning the state of advancement of GlobaLeaks during the period financed by the OTF Project – July 2014 to January 2016 and OTF Project 2017-2018 (ongoing).

### Radio Free Asia Freedom 2 Connect Grant
The [following page](https://github.com/globaleaks/GlobaLeaks/wiki/Reports-for-the-Radio-Free-Asia-Freedom-2-Connect-Grant) lists the monthly reports concerning the state of advancement of GlobaLeaks during the period financed by the Freedom 2 Connect Grant – June 2012 to April 2013