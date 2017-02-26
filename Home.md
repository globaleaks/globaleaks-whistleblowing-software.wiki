# GlobaLeaks
[GlobaLeaks](https://www.globaleaks.org) is an open-source, free software intended to enable secure and anonymous whistleblowing initiatives developed by the [Hermes Center for Transparency and Digital Human Rights](https://www.hermescenter.org).

- Consult our non-technical [guidelines for whistleblowing initiatives](https://docs.google.com/document/d/1Y5h_lSZq-MsefH1LkEjHN5uOfEccyyI4oJgd7tm2Iho/pub) to plan and organize your whistleblowing initiative.

- For instructions about how __to install__ the platform follow this [guide](https://github.com/globaleaks/GlobaLeaks/wiki/Installation-Guide).

- If you need technical support, have general questions or new ideas on using GlobaLeaks, please post your message on [Community Support Forum](https://forum.globaleaks.org).

- For non-profit support of investigative journalism, activism, or human rights defense, contact the [Hermes Center](mailto:projects@hermescenter.org).

- For Media Inquiries, [drop us an email](mailto:media@globaleaks.org).

- If you find a bug or have a request for a featureOpen an issue on [Github](https://github.com/globaleaks/GlobaLeaks/issues/).

- Join our irc channel #globaleaks on irc.oftc.net or use the [web chat](https://webchat.oftc.net/?nick=gl-guest.&channels=globaleaks) to chat with the developers.

- If you need professional support please use this [form](https://www.globaleaks.org/contact/).

# Donate
To support the GlobaLeaks project you can help us with donations that will goes entirely to the software development.

[Help us by sending us a small donation!](https://www.globaleaks.org)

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

## Project Reporting
### Radio Free Asia Freedom 2 Connect Grant
The [following page](https://github.com/globaleaks/GlobaLeaks/wiki/Reports-for-the-Radio-Free-Asia-Freedom-2-Connect-Grant) lists the monthly reports concerning the state of advancement of GlobaLeaks during the period financed by the Freedom 2 Connect Grant – June 2012 to April 2013.

### Open Technology Fund Project
This page [following page](https://github.com/globaleaks/GlobaLeaks/wiki/Reports-for-the-OTF-Project) lists the monthly reports concerning the state of advancement of GlobaLeaks during the period financed by the OTF Project – July 2014 to January 2016.
