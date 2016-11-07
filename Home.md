# GlobaLeaks
[GlobaLeaks](https://www.globaleaks.org) is an open-source, free software intended to enable secure and anonymous whistleblowing initiatives developed by the [Hermes Center for Transparency and Digital Human Rights](https://www.hermescenter.org).

Consult our non-technical [guidelines for whistleblowing initiatives](https://docs.google.com/document/d/1Y5h_lSZq-MsefH1LkEjHN5uOfEccyyI4oJgd7tm2Iho/pub) to plan and organise your whistleblowing initiative.

Feature improvements and bug fixes to GlobaLeaks are detailed in the [CHANGELOG](https://raw.githubusercontent.com/globaleaks/GlobaLeaks/master/CHANGELOG)

Requests for help and inquiries about the software can be directed to the GlobaLeaks Mailing List [globaleaks-talk@lists.globaleaks.org](https://lists.ghserv.net/mailman/listinfo/globaleaks-talk), or get an immediate response in the [IRC chatroom](https://kiwiirc.com/client/irc.oftc.net/?nick=gl-?#globaleaks)

Follow along on [Twitter](https://twitter.com/globaleaks) [![Twitter](http://i.imgur.com/wWzX9uB.png)](https://twitter.com/globaleaks) and [Facebook](https://www.facebook.com/globaleaks) [![Facebook](http://i.imgur.com/fep1WsG.png)](https://www.facebook.com/globaleaks)

[The Hermes Center for Transparency and Digital Human Rights](http://logioshermes.org) – the organisation established to support GlobaLeaks – wants to help other organisations with good intentions set up whistleblowing initiatives. We recommend you follow the [GlobaLeaks Fast Track Program](https://docs.google.com/document/d/1uUQXCpM-9Oc0o5ICD8jAEhSABa2tnx0XQNnmoU0E5mM/pub). This is a collaborative workflow to quickly and safely get a GlobaLeaks installation up and running.

If you need to contact us privately to propose a specific whistleblowing initiative or involve the Hermes Center in a formal capacity, please [contact us directly](http://logioshermes.org/home/about-mission/contacts/). We'd love to help you out!

# Donate
Helping software development of GlobaLeaks is possible by clicking one of the options below.

[![Bitcoin](https://bitpay.com/img/donate-button-sm.png)](https://www.globaleaks.org/bitcoin.html) [![PayPal](https://www.paypalobjects.com/en_US/i/btn/x-click-butcc-donate.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id= 22CAHH6GRRCTC) [![Subscription](https://www.paypalobjects.com/en_US/i/btn/btn_subscribeCC_LG.gif)](https://globaleaks.org/paypal.html) [![Flattr](http://api.flattr.com/button/flattr-badge-large.png)](https://flattr.com/submit/auto?user_id=GlobaLeaks&url=https://github.com/globaleaks/globaleaks&title=GlobaLeaks&language=en&tags=github&category=software)

# GlobaLeaks Documentation
The following sections form the complete documentation of the GlobaLeaks project:

* [Glossary](https://github.com/globaleaks/GlobaLeaks/wiki/Glossary) - presents the terminology used throughout GlobaLeaks.
* [Architecture](https://github.com/globaleaks/GlobaLeaks/wiki/Architecture) - explains the foundation and concepts that underpin GlobaLeaks.
* [Setup Guide](https://github.com/globaleaks/GlobaLeaks/wiki#setup_guide) - guidelines for setup and best practices for organisations.
* [Software Security](https://github.com/globaleaks/GlobaLeaks/wiki#software-security) - security features of Globaleaks.
* [Software Development](https://github.com/globaleaks/GlobaLeaks/wiki#software-development) - the process of making GlobaLeaks what it is.
* [Infrastructure](https://github.com/globaleaks/GlobaLeaks/wiki#infrastructure) - the testing and development infrastructure.

## Setup Guide
The following documents are the technical and operational corpus for setting up a GlobaLeaks based Whistleblowing Site:
 * [[Technical Requirements]] - prerequisites to GlobaLeaks.
 * [[Installation Guide]] - installation and setup of GlobaLeaks.
 * [Quick Setup Guide](https://github.com/globaleaks/GlobaLeaks/wiki/Installing-GlobaLeaks-Tor2web-Letsencrypt) - use of GlobaLeaks with Tor2web and HTTPS with a gratis digital certificate from Lets Encrypt.
 * [[Configuration Guide]] - how to set up GlobaLeaks.
 * [[Advanced Configuration]] - the more obscure and in-depth system settings.
 * [[Customization Guide]] - adjust and customize GlobaLeaks to suit your whistleblowing site.
 * [[Troubleshooting Guide]] - debug GlobaLeaks if something doesn't work.
 * [[Upgrade Guide]] - stay up to date.
 * [[Integration Guide]] - use GlobaLeaks within third party websites.

## Software Security
The security and anonymity features built into GlobaLeaks:

* [Threat Model](https://docs.google.com/document/d/1niYFyEar1FUmStC03OidYAIfVJf18ErUFwSWCmWBhcA/pub) - an overview of GlobaLeaks with regards to security considerations.
* [Application Security Design and Details](https://docs.google.com/document/d/1SMSiAry7x5XY9nY8GAejJD75NWg7bp7M1PwXSiwy62U/pub)
* [Operating System Security](https://github.com/globaleaks/GlobaLeaks/wiki/Operating-system-security) - protective features applied by GlobaLeaks.
* [Encryption](https://github.com/globaleaks/GlobaLeaks/wiki/Encryption) - protect of data in GlobaLeaks
* [Penetration Tests](https://github.com/globaleaks/GlobaLeaks/wiki/Penetration-Tests) - all PT and Security Audits performed against GlobaLeaks
* [Security Awareness](https://github.com/globaleaks/GlobaLeaks/wiki/Security-Awareness) - Tips and privacy warnings in the user interface

## Software Development
Consult first the [Glossary](https://github.com/globaleaks/GlobaLeaks/wiki/Glossary) and familiarise yourself with the terms used.
For a general understanding of the project, you can read the [GlobaLeaks Project Plan](https://docs.google.com/document/d/1vJDGwebP8GOavZ6EniAnKeAwBBc6lHkMJ-ux1AHxCc8/pub).
A deeper understanding of GlobaLeaks' architecture can be attained by reading [Architecture Document](https://github.com/globaleaks/GlobaLeaks/wiki/Architecture).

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
| Branch | Build status | Browser compatibility
| ------------- |:-------------:|:-------------:|:-------------:|:-------------:|
| [master](https://github.com/globaleaks/GlobaLeaks/tree/master) | [![Build Status](https://travis-ci.org/globaleaks/GlobaLeaks.svg?branch=master)](https://travis-ci.org/globaleaks/GlobaLeaks) | [![Browser Status](https://badges.herokuapp.com/sauce/globaleaks?tag=master&labels=none)](https://saucelabs.com/u/globaleaks)
| [devel](https://github.com/globaleaks/GlobaLeaks/tree/devel) | [![Build Status](https://travis-ci.org/globaleaks/GlobaLeaks.svg?branch=devel)](https://travis-ci.org/globaleaks/GlobaLeaks) | [![Browser Status](https://badges.herokuapp.com/sauce/globaleaks?tag=devel&labels=none)](https://saucelabs.com/u/globaleaks)

### Code quality:
| Branch | Codacy | Coveralls
| ------------- |:-------------:|:-------------:|:-------------:|
| [master](https://github.com/globaleaks/GlobaLeaks/tree/master) | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/829f1847c5794c758e17d6e939cb76f0?branch=master)](https://www.codacy.com/app/GlobaLeaks/GlobaLeaks) | [![Coverage Status](https://coveralls.io/repos/globaleaks/GlobaLeaks/badge.svg?branch=master)](https://coveralls.io/r/globaleaks/GlobaLeaks?branch=master)
| [devel](https://github.com/globaleaks/GlobaLeaks/tree/master) | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/829f1847c5794c758e17d6e939cb76f0?branch=master)](https://www.codacy.com/app/GlobaLeaks/GlobaLeaks) | [![Coverage Status](https://coveralls.io/repos/globaleaks/GlobaLeaks/badge.svg?branch=devel)](https://coveralls.io/r/globaleaks/GlobaLeaks?branch=devel)

### Release Procedure 
The [[Release Procedure]] outlines preparation and publishing of new versions of GlobaLeaks.

### Releases Archive
GlobaLeaks releases are archived in our official deb repository: [deb.globaleaks.org](https://deb.globaleaks.org/)

## Infrastructure
The GlobaLeaks team makes use of several cloud services and donated servers to manage various services related to the project.

This section describes our own computing infrastructure. *Please note* that we do not accept leaks or submissions. This infrastructure is only used for project development.

 * [[Cloud Services]] that run GlobaLeaks development infrastructure.
 * [[Dedicated Servers]] that run GlobaLeaks testing and development instances.

## Software License

GlobaLeaks is free software released under the [GNU Affero General Public License v3](https://github.com/globaleaks/GlobaLeaks/blob/master/LICENSE).

GlobaLeaks makes use of a plethora of other free software projects. For a list of software used in GlobaLeaks refer to the [[Technology Selection]].

## Grant Reporting
### Radio Free Asia Freedom 2 Connect Grant
The [following page](https://github.com/globaleaks/GlobaLeaks/wiki/Reports-for-the-Radio-Free-Asia-Freedom-2-Connect-Grant) lists the monthly reports concerning the state of advancement of GlobaLeaks during the period financed by the Freedom 2 Connect Grant – June 2012 to April 2013.

### Open Technology Fund Grant
This page [following page](https://github.com/globaleaks/GlobaLeaks/wiki/Reports-for-the-OTF-Grant) lists the monthly reports concerning the state of advancement of GlobaLeaks during the period financed by the OTF Grant – July 2014 to January 2016.