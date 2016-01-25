# GlobaLeaks
GlobaLeaks is a project aimed at creating a secure and anonymous whistleblowing platform.

You can read our [guidelines for whistleblowing initiatives](https://docs.google.com/document/d/1Y5h_lSZq-MsefH1LkEjHN5uOfEccyyI4oJgd7tm2Iho/pub) for GlobaLeaks adopters as a non technical user to plan and organize your whistleblowing initiative.

Here the you can access the [Changelog](https://raw.githubusercontent.com/globaleaks/GlobaLeaks/master/CHANGELOG) detailing Feature improvements and bugfixes.

If you need help with the software write your inquiry to the GlobaLeaks Mailing List [globaleaks-talk@lists.globaleaks.org](https://lists.ghserv.net/mailman/listinfo/globaleaks-talk), IRC chat on [irc.oftc.net channel #globaleaks](https://irc.lc/OFTC/globaleaks/GL_github_user) .

Follow us on [Twitter](https://twitter.com/globaleaks) [![Twitter](http://i.imgur.com/wWzX9uB.png)](https://twitter.com/globaleaks) and [Facebook](https://www.facebook.com/globaleaks) [![Facebook](http://i.imgur.com/fep1WsG.png)](https://www.facebook.com/globaleaks)

We want to help organization willing to setup a Whistleblowing Initiative for good purposes, we do recommend to follow our [GlobaLeaks Fast Track Program](https://docs.google.com/document/d/1uUQXCpM-9Oc0o5ICD8jAEhSABa2tnx0XQNnmoU0E5mM/pub) to follow a workflow of work together to get your GlobaLeaks quickly up & running.

If you need to contact us privately to propose Whistleblowing specific projects, to involve us as Hermes Center, please do [Contact Us Directly](http://logioshermes.org/home/about-mission/contacts/), we'd love to help you out!

# Donate
To support GlobaLeaks Project you can help us with donations that will goes entirely for the software development! 

[![Bitcoin](https://bitpay.com/img/donate-button-sm.png)](https://www.globaleaks.org/bitcoin.html) [![PayPal](https://www.paypalobjects.com/en_US/i/btn/x-click-butcc-donate.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id= 22CAHH6GRRCTC) [![Subscription](https://www.paypalobjects.com/en_US/i/btn/btn_subscribeCC_LG.gif)](https://globaleaks.org/paypal.html) [![Flattr](http://api.flattr.com/button/flattr-badge-large.png)](https://flattr.com/submit/auto?user_id=GlobaLeaks&url=https://github.com/globaleaks/globaleaks&title=GlobaLeaks&language=en&tags=github&category=software)

# GlobaLeaks Documentation
The following sections represent GlobaLeaks documentation:

* [Glossary](https://github.com/globaleaks/GlobaLeaks/wiki/Glossary) section describes GlobaLeaks jargon
* [Architecture](https://github.com/globaleaks/GlobaLeaks/wiki/Architecture) explain GlobaLeaks architecture and concepts
* [Setup Guide](https://github.com/globaleaks/GlobaLeaks/wiki#setup_guide) section provides setup guidelines
* [Software Security](https://github.com/globaleaks/GlobaLeaks/wiki#software-security) section provides description of Globaleaks security features
* [Software Development](https://github.com/globaleaks/GlobaLeaks/wiki#software-development) section documents Globaleaks Software development
* [Infrastructure](https://github.com/globaleaks/GlobaLeaks/wiki#infrastructure) section describes our own development architecture

## Setup Guide
The following documents are the technical and operational corpus for setting up a GlobaLeaks based Whistleblowing Site:
 * [[Technical Requirements]] to setup GlobaLeaks
 * [[Installation Guide]] on how setup GlobaLeaks
 * [Quick Setup Guide](https://github.com/globaleaks/GlobaLeaks/wiki/Installing-GlobaLeaks-Tor2web-Letsencrypt) to setup GlobaLeaks in HTTPS with Tor2web and Letsencrypt free digital certificate
 * [[Configuration Guide]] on how to configure GlobaLeaks
 * [[Customization Guide]] on how to customize GlobaLeaks's interfaces to adjust for your whistleblowing site
 * [[Troubleshooting Guide]] on how to debug GlobaLeaks if something doesn't work
 * [[Advanced Configuration]] on how to tweak deeply how GlobaLeaks works
 * [[Upgrade Guide]] on how to properly upgrade a GlobaLeaks system
 * [[Integration Guide]] on how to integrate GlobaLeaks within third party websites

## Software Security
Listed in the following are the documents relevant to the GlobaLeaks security and anonymity protection:

* [Threat Model](https://docs.google.com/document/d/1niYFyEar1FUmStC03OidYAIfVJf18ErUFwSWCmWBhcA/pub) of GlobaLeaks with overall security consideration
* [Application Security Design and Details](https://docs.google.com/document/d/1SMSiAry7x5XY9nY8GAejJD75NWg7bp7M1PwXSiwy62U/pub) of GlobaLeaks
* [Operating System Security](https://github.com/globaleaks/GlobaLeaks/wiki/Operating-system-security) features that are applied by GlobaLeaks
* [Encryption](https://github.com/globaleaks/GlobaLeaks/wiki/Encryption) features to protect data in GlobaLeaks
* [Penetration Tests](https://github.com/globaleaks/GlobaLeaks/wiki/Penetration-Tests) and Security Audits that has been done on GlobaLeaks
* [Security Awareness](https://github.com/globaleaks/GlobaLeaks/wiki/Security-Awareness) and privacy warning on the user interface

## Software Development
The first thing to look at, in order to understand the jargon used across the
project, is the [Glossary](https://github.com/globaleaks/GlobaLeaks/wiki/Glossary).
To get a deeper understanding of GlobaLeaks' architecture you should read the
[Architecture Document](https://github.com/globaleaks/GlobaLeaks/wiki/Architecture).
For a general understanding of the project at large, you can read the [GlobaLeaks Project Plan](https://docs.google.com/document/d/1vJDGwebP8GOavZ6EniAnKeAwBBc6lHkMJ-ux1AHxCc8/pub)

### Software Development Guidelines
If you are approaching to the development of GlobaLeaks we would suggest you to read the following guidelines:
- [How to setup a GlobaLeaks development environment](https://github.com/globaleaks/GlobaLeaks/wiki/setting-up-globaleaks-development-environment)
- [Code styles guidelines for Backend development](https://github.com/globaleaks/GlobaLeaks/wiki/code-style-guidelines-for-globaleaks-backend-development)
- [Code styles guidelines for Client development](https://github.com/globaleaks/GlobaLeaks/wiki/code-style-guidelines-for-globaleaks-client-development)

### Software Localization and Internationalization
GlobaLeaks software is currently localized and internationalized in [more than 20 languages](https://www.transifex.com/projects/p/globaleaks/).

The work on translation is performed in collaboration with the [Localization Lab](http://www.localizationlab.org) and with help of the [Transifex](https://www.transifex.com/projects/p/globaleaks/) volunteers community.

To read more on how translation is performed and you you could help on this side visit the [Localization Lab guidelines](http://www.localizationlab.org/translator-getting-started-guide).

### Unit-Testing
GlobaLeaks codebase is kept continuosly under Unit Testing thanks to the [Travis CI](https://travis-ci.org/), [Coveralls](https://coveralls.io/) and [Code Climate](https://codeclimate.com) cloud services.

## Build Status
| Branch | Build status | Code coverage
| ------------- |:-------------:|:-------------:|:-------------:|
| [master](https://github.com/globaleaks/GlobaLeaks/tree/master) | [![Build Status](https://travis-ci.org/globaleaks/GlobaLeaks.svg?branch=master)](http://travis-ci.org/globaleaks/GlobaLeaks) | [![Coverage Status](https://coveralls.io/repos/globaleaks/GlobaLeaks/badge.svg?branch=master)](https://coveralls.io/r/globaleaks/GlobaLeaks?branch=master)
| [devel](https://github.com/globaleaks/GlobaLeaks/tree/devel) | [![Build Status](https://travis-ci.org/globaleaks/GlobaLeaks.svg?branch=devel)](http://travis-ci.org/globaleaks/GlobaLeaks) | [![Coverage Status](https://coveralls.io/repos/globaleaks/GlobaLeaks/badge.svg?branch=devel)](https://coveralls.io/r/globaleaks/GlobaLeaks?branch=devel)

Browser compatibility:

[![Saucelabs Test Status](https://saucelabs.com/browser-matrix/globaleaks.svg)](https://saucelabs.com/u/globaleaks)

Code quality:

[![Code Climate](https://codeclimate.com/github/globaleaks/GlobaLeaks/badges/gpa.svg)](https://codeclimate.com/github/globaleaks/GlobaLeaks)
### Release Procedure 
 * [[Release Procedure]] on how to prepare and release a GlobaLeaks version.

### Releases Archive
GlobaLeaks releases are archived on our official deb repository: [deb.globaleaks.org](https://deb.globaleaks.org/)

## Infrastructure
In GlobaLeaks we make use of a set of Cloud Services and of an own Linux Server to manage various stuff related to the project.

This section describe our own infrastructure. Please note that we do not accept leaks or submission and this infrastructure is only used for the project development.

 * [[Cloud Services]] that keep running GlobaLeaks stuff
 * [[Dedicated Servers]] that keep running GlobaLeaks stuff

## Software License

GlobaLeaks is free software released under the [GNU Affero General Public License v3](https://github.com/globaleaks/GlobaLeaks/blob/master/LICENSE).

GlobaLeaks makes use of a plethora of selected free software. For the list of software used in GlobaLeaks refer to [[Technology Selection]].

## Grant Reporting
### Radio Free Asia Freedom 2 Connect Grant
At the [following page](https://github.com/globaleaks/GlobaLeaks/wiki/Radio-Free-Asia-Freedom-2-Connect-Grant-Reporting) are collected the monthly reports of the state of advancement during the period financed by the Freedom 2 Connect Grant (June 2012 to April 2013)

### Open Tech Fund Grant
At the [following page](https://github.com/globaleaks/GlobaLeaks/wiki/OTF-Reporting) are collected the monthly reports of the state of advancement during the period financed by the OTF Grant (July 2014 to January 2016; actually ongoing)