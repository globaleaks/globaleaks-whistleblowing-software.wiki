# GlobaLeaks's Developer Documentation
[GlobaLeaks](https://www.globaleaks.org) is an open-source, free software intended to enable secure and anonymous whistleblowing initiatives developed by the [Hermes Center for Transparency and Digital Human Rights](https://www.hermescenter.org).

The following sections form the GlobaLeaks's Developer Documentation.

For the user manual refer to the [GlobaLeaks's User Manual](https://docs.globaleaks.org/).

For Italian Audience, an article to the Rules that Public Agencies must follows to modify GlobaLeaks and redistribuite the modification: [Regole di Riuso a cui devono attenersi le Pubbliche Amministrazioni che modificano il software di Whistleblowing GlobaLeaks](https://www.globaleaks.org/it/anticorruzione/regole-di-riuso-a-cui-devono-attenersi-le-pubbliche-amministrazioni-che-modificano-il-software-di-whistleblowing-globaleaks/)

## Software Development

### Software Development Guidelines
If you plan to contribute to the development of GlobaLeaks, the following setup and style guides is suggested reading:

- [How to setup a GlobaLeaks development environment](https://github.com/globaleaks/GlobaLeaks/wiki/setting-up-globaleaks-development-environment)
- [Code styles guidelines for Backend development](https://github.com/globaleaks/GlobaLeaks/wiki/code-style-guidelines-for-globaleaks-backend-development)
- [Code styles guidelines for Client development](https://github.com/globaleaks/GlobaLeaks/wiki/code-style-guidelines-for-globaleaks-client-development)

### Unit-Testing
The GlobaLeaks codebase is continuously and comprehensively unit tested thanks to both [Travis CI](https://travis-ci.org/), [Codacy](https://codacy.com) and [Saucelabs](https://saucelabs.com/).

#### Build Quality Indicators
| Branch | Status | Quality | Coverage | Browser Compatibility
| :---: | :---: | :---: | :---: | :---: |
| [master](https://github.com/globaleaks/GlobaLeaks/tree/master) | [![Build Status](https://travis-ci.org/globaleaks/GlobaLeaks.svg?branch=master)](https://travis-ci.org/globaleaks/GlobaLeaks) | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/4e072e7e5287478fa56468f3719d94ef?branch=master)](https://www.codacy.com/app/GlobaLeaks/GlobaLeaks) | [![Codacy Badge](https://api.codacy.com/project/badge/Coverage/4e072e7e5287478fa56468f3719d94ef?branch=master)](https://www.codacy.com/app/GlobaLeaks/GlobaLeaks) | [![Browser Status](https://badges.herokuapp.com/sauce/globaleaks?tag=master&labels=none)](https://saucelabs.com/u/globaleaks)
| [devel](https://github.com/globaleaks/GlobaLeaks/tree/devel) | [![Build Status](https://travis-ci.org/globaleaks/GlobaLeaks.svg?branch=devel)](https://travis-ci.org/globaleaks/GlobaLeaks) | [![Codacy Badge](https://api.codacy.com/project/badge/Grade/4e072e7e5287478fa56468f3719d94ef?branch=devel)](https://www.codacy.com/app/GlobaLeaks/GlobaLeaks) | [![Codacy Badge](https://api.codacy.com/project/badge/Coverage/4e072e7e5287478fa56468f3719d94ef?branch=devel)](https://www.codacy.com/app/GlobaLeaks/GlobaLeaks) | [![Browser Status](https://badges.herokuapp.com/sauce/globaleaks?tag=devel&labels=none)](https://saucelabs.com/u/globaleaks)

### Release Procedure 
The [[Release Procedure]] outlines preparation and publishing of new versions of GlobaLeaks.

### Releases Archive
GlobaLeaks releases are archived in our official deb repository: [deb.globaleaks.org](https://deb.globaleaks.org/)

## Software License

GlobaLeaks is free software released under the [GNU Affero General Public License v3](https://github.com/globaleaks/GlobaLeaks/blob/master/LICENSE).

GlobaLeaks makes use of a plethora of other free software projects. For a list of software used in GlobaLeaks refer to the [[Technology Selection]].

## Project Reporting

### Open Technology Fund Project
This page [following page](https://github.com/globaleaks/GlobaLeaks/wiki/Reports-for-the-OTF-Project) lists the monthly reports concerning the state of advancement of GlobaLeaks during the period financed by the OTF Project – July 2014 to January 2016 and OTF Project 2017-2018.

### Radio Free Asia Freedom 2 Connect Grant
The [following page](https://github.com/globaleaks/GlobaLeaks/wiki/Reports-for-the-Radio-Free-Asia-Freedom-2-Connect-Grant) lists the monthly reports concerning the state of advancement of GlobaLeaks during the period financed by the Freedom 2 Connect Grant – June 2012 to April 2013
