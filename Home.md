# GlobaLeaks
GlobaLeaks is a project aimed at creating a secure and anonymous whistleblowing platform.

As a non technical individual, you can read our [guidelines for whistleblowing initiatives](https://docs.google.com/document/d/1Y5h_lSZq-MsefH1LkEjHN5uOfEccyyI4oJgd7tm2Iho/pub) to plan and organize your whistleblowing initiative.

You can view the [Changelog](https://raw.githubusercontent.com/globaleaks/GlobaLeaks/master/CHANGELOG) which details feature improvements and bug fixes to GlobaLeaks.

If you need help with the software write your inquiry to the GlobaLeaks Mailing List [globaleaks-talk@lists.globaleaks.org](https://lists.ghserv.net/mailman/listinfo/globaleaks-talk), or ask in IRC via [irc.oftc.net channel #globaleaks](https://irc.lc/OFTC/globaleaks/GL_github_user).

Follow us on [Twitter](https://twitter.com/globaleaks) [![Twitter](http://i.imgur.com/wWzX9uB.png)](https://twitter.com/globaleaks) and [Facebook](https://www.facebook.com/globaleaks) [![Facebook](http://i.imgur.com/fep1WsG.png)](https://www.facebook.com/globaleaks)

[The Hermes Center for Transparency and Digital Human Rights](http://logioshermes.org) – the organization established to support GlobaLeaks – wants to help organizations with good intentions setup whistleblowing initiatives. We recommend that you follow the [GlobaLeaks Fast Track Program](https://docs.google.com/document/d/1uUQXCpM-9Oc0o5ICD8jAEhSABa2tnx0XQNnmoU0E5mM/pub). This is a collaborative workflow that can quickly and safely get a GlobaLeaks installation up and running.

If you need to contact us privately to propose a specific whistleblowing project or to involve the Hermes Center in a formal capacity please [contact us directly](http://logioshermes.org/home/about-mission/contacts/). We'd love to help you out!

# Donate
You can directly support the software development of GlobaLeaks by donating via one of the options below.

[![Bitcoin](https://bitpay.com/img/donate-button-sm.png)](https://www.globaleaks.org/bitcoin.html) [![PayPal](https://www.paypalobjects.com/en_US/i/btn/x-click-butcc-donate.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id= 22CAHH6GRRCTC) [![Subscription](https://www.paypalobjects.com/en_US/i/btn/btn_subscribeCC_LG.gif)](https://globaleaks.org/paypal.html) [![Flattr](http://api.flattr.com/button/flattr-badge-large.png)](https://flattr.com/submit/auto?user_id=GlobaLeaks&url=https://github.com/globaleaks/globaleaks&title=GlobaLeaks&language=en&tags=github&category=software)

# GlobaLeaks Documentation
The following sections form the complete documentation of the GlobaLeaks project:

* The [Glossary](https://github.com/globaleaks/GlobaLeaks/wiki/Glossary) describes the terminology used throughout GlobaLeaks.
* The [Architecture](https://github.com/globaleaks/GlobaLeaks/wiki/Architecture) section explains the architecture and concepts that underpin GlobaLeaks.
* The [Setup Guide](https://github.com/globaleaks/GlobaLeaks/wiki#setup_guide) section provides setup guidelines and best practices for organizations.
* The [Software Security](https://github.com/globaleaks/GlobaLeaks/wiki#software-security) section describes the security features of Globaleaks.
* The [Software Development](https://github.com/globaleaks/GlobaLeaks/wiki#software-development) section documents the software development process.
* The [Infrastructure](https://github.com/globaleaks/GlobaLeaks/wiki#infrastructure) section describes the testing and development infrastructure.

## Setup Guide
The following documents are the technical and operational corpus for setting up a GlobaLeaks based Whistleblowing Site:
 * The [[Technical Requirements]] describe what is needed to setup GlobaLeaks.
 * The [[Installation Guide]] explains how to install and setup GlobaLeaks.
 * The [Quick Setup Guide](https://github.com/globaleaks/GlobaLeaks/wiki/Installing-GlobaLeaks-Tor2web-Letsencrypt) explains how to use GlobaLeaks with Tor2web and HTTPS via a free digital certificate from Lets Encrypt.
 * The [[Configuration Guide]] explains how to configure GlobaLeaks.
 * The [[Advanced Configuration]] page describes how to change more obscure system settings.
 * The [[Customization Guide]] explains how to adjust and customize GlobaLeaks for your whistleblowing site.
 * The [[Troubleshooting Guide]] explains how to debug GlobaLeaks if something doesn't work.
 * The [[Upgrade Guide]] explains how to properly upgrade a GlobaLeaks system.
 * The [[Integration Guide]] explains how to integrate GlobaLeaks within third party websites.

## Software Security
The documents relevant to the security and anonymity features built into GlobaLeaks are listed below:

* [Threat Model](https://docs.google.com/document/d/1niYFyEar1FUmStC03OidYAIfVJf18ErUFwSWCmWBhcA/pub) of GlobaLeaks with overall security consideration
* [Application Security Design and Details](https://docs.google.com/document/d/1SMSiAry7x5XY9nY8GAejJD75NWg7bp7M1PwXSiwy62U/pub) of GlobaLeaks
* [Operating System Security](https://github.com/globaleaks/GlobaLeaks/wiki/Operating-system-security) features that are applied by GlobaLeaks
* [Encryption](https://github.com/globaleaks/GlobaLeaks/wiki/Encryption) features to protect data in GlobaLeaks
* [Penetration Tests](https://github.com/globaleaks/GlobaLeaks/wiki/Penetration-Tests) and Security Audits that have been performed against GlobaLeaks
* [Security Awareness](https://github.com/globaleaks/GlobaLeaks/wiki/Security-Awareness) and privacy warnings in the user interface

## Software Development
In order to understand the jargon used across the
project, the first thing to look at is the [Glossary](https://github.com/globaleaks/GlobaLeaks/wiki/Glossary).
To get a deeper understanding of GlobaLeaks' architecture you should read the
[Architecture Document](https://github.com/globaleaks/GlobaLeaks/wiki/Architecture).
For a general understanding of the project, you can read the [GlobaLeaks Project Plan](https://docs.google.com/document/d/1vJDGwebP8GOavZ6EniAnKeAwBBc6lHkMJ-ux1AHxCc8/pub).

### Software Development Guidelines
If you plan to contribute to the development of GlobaLeaks we suggest you read the following setup and style guides:

- [How to setup a GlobaLeaks development environment](https://github.com/globaleaks/GlobaLeaks/wiki/setting-up-globaleaks-development-environment)
- [Code styles guidelines for Backend development](https://github.com/globaleaks/GlobaLeaks/wiki/code-style-guidelines-for-globaleaks-backend-development)
- [Code styles guidelines for Client development](https://github.com/globaleaks/GlobaLeaks/wiki/code-style-guidelines-for-globaleaks-client-development)

### Software Localization and Internationalization
The GlobaLeaks software is currently localized and internationalized in [more than 20 languages](https://www.transifex.com/projects/p/globaleaks/).

Many committed volunteers in coordination with the [Localization Lab](http://www.localizationlab.org) actively translate the GlobaLeaks project on [Transifex](https://www.transifex.com/projects/p/globaleaks/).

To read more about how the translation works and how you can help, visit the [Localization Lab's translator guide](http://www.localizationlab.org/guide).

### Unit-Testing
The GlobaLeaks codebase is continuously and comprehensively unit tested thanks to [Travis CI](https://travis-ci.org/), [Coveralls](https://coveralls.io/), and [Code Climate](https://codeclimate.com).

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
Read the [[Release Procedure]] for a description of how new versions of GlobaLeaks are prepared and published.

### Releases Archive
GlobaLeaks releases are archived on our official deb repository: [deb.globaleaks.org](https://deb.globaleaks.org/)

## Infrastructure
The GlobaLeaks team makes use of several cloud services and donated servers to manage various services related to the project.

This section describe our own computing infrastructure. *Please note* that we do not accept leaks or submission. This infrastructure is only used for the project development.

 * [[Cloud Services]] that run GlobaLeaks development infrastructure.
 * [[Dedicated Servers]] that run GlobaLeaks testing and development instances.

## Software License

GlobaLeaks is free software released under the [GNU Affero General Public License v3](https://github.com/globaleaks/GlobaLeaks/blob/master/LICENSE).

GlobaLeaks makes use of a plethora of other free software projects. For a list of software used in GlobaLeaks refer to [[Technology Selection]].

## Grant Reporting
### Radio Free Asia Freedom 2 Connect Grant
The [following page](https://github.com/globaleaks/GlobaLeaks/wiki/Radio-Free-Asia-Freedom-2-Connect-Grant-Reporting) lists the monthly reports concerning the state of advancement of GlobaLeaks during the period financed by the Freedom 2 Connect Grant – June 2012 to April 2013.

### Open Tech Fund Grant
The [following page](https://github.com/globaleaks/GlobaLeaks/wiki/OTF-Reporting) lists the monthly reports concerning the state of advancement of GlobaLeaks during the period financed by the OTF Grant – July 2014 to January 2016.