Several encryption functionalities are used secure the application and safeguard the integrity of the data being submitted by the whistleblower.
Here you will find summarize all ways GlobaLeaks uses encryption along with future plans.

#### Encryption features
Currently used in GlobaLeaks:

##### PGP File Encryption
Files uploaded by the whistleblower are encrypted with the PGP keys of the recipients.
The files are encrypted individually, only with each single revipients PGP key, in order to avoid PGP-Key-Id leak, and asynchronously, in order to avoid a kind of resource exhaustion attack.

##### Configurable File Encryption Policy
GlobaLeaks provide a file encryption policy that, by default, does not allow a whistleblower to apply for a submission to a recipient that doesn't have their own PGP public key configured properly.
However, it is possible to disable such strict policy in the advanced settings by selecting "**Enable insecure configuration without PGP encryption**.", All the users (whistleblowers, admin, recipients) will be notified of this condition.

##### AES File Encryption
Files being uploaded are encrypted with a temporary, symmetric AES-key in order to avoid writing any part of an unencrypted file's data chunk to disk. The encryption is done in "streaming" by using AES 128bit in CTR mode.
The key files are stored temporarily to /dev/shm/ (ramdisk) and are unique for each file being uploaded. 
That way the file can be later processed for the PGP-encryption, being resilient also if the GlobaLeaks application is restarted (due to for example a software upgrade). 

##### PGP Email Encryption
All email notifications sent to the recipients are encrypted with PGP by default.

##### Password Encryption
All the passwords of recipients and the admin that are being stored to the database are hashed using scrypt as described in the [Password Storage](https://docs.google.com/a/apps.globaleaks.org/document/d/1SMSiAry7x5XY9nY8GAejJD75NWg7bp7M1PwXSiwy62U/edit#heading=h.ibk1v235g7wb) section of the Application Security Design and Details document.

##### UUIDv4 Randomness
All the submissions and files are identified by a UUIDv4. The generation of UUIDv4 generation is enforced trough the use of os.urandom .

##### TLS for SMTP Notification
All of the notification are sent trough SMTP over TLS encrypted channel by using SMTP/TLS or SMTPS, depending on the configuration.

#### Encryption Libraries
The following encryption libraries are used to various ends:

* [PyOpenSSL](https://github.com/pyca/pyopenssl)
* [Python-Cryptography](https://cryptography.io)
* [Python-GnuPG](http://pythonhosted.org/python-gnupg/index.html)
* [Py-scrypt](https://bitbucket.org/mhallin/py-scrypt/src)

#### Future Encryption Improvements
Further improvement to data encryption in GlobaLeaks is detailed below.

##### Client Side OpenPGP.js Encryption
We want to have integrated support for PGP-encryption directly into the browser as a way to further improve the security but especially to reduce the complexity of using PGP. We plan to use [OpenPGP.js](http://openpgpjs.org) and that's going to be a major implementation. Here the [Draft Security Model](https://docs.google.com/a/apps.globaleaks.org/document/d/1L8yVgarISeIxIvsFgoT3cF1MYzhEa6YyZzOAsAvR-yY/edit#heading=h.45ldo2cp1o25) for the client-side encryption, to be done in a multi-step, configurable security model.

##### Remove GnuPG in place of pure python OpenPGP stack
We want to switch to a pure python implementation of OpenPGP (server-side) in order to reduce the dependencies and to further improve the security of our apparmor sandbox .
Discussed currently is the use of [OpenPGP-Python](https://github.com/globaleaks/GlobaLeaks/issues/860) ported on Cryptography in place of Python-GnuPG.

##### Disk Encryption
We want to integrate Linux's [LuKS disk encryption](https://github.com/globaleaks/GlobaLeaks/issues/159
) in order to have protection of all the data in /var/globaleaks/ .

##### Entropy generation
The main source of entropy for the platform is /dev/urandom.

In order to increase the entropy available into the system, the platform integrate the [```haveged algorithm```](https://github.com/globaleaks/GlobaLeaks/issues/720).

The solution integrated for this is the [```haveged daemon```](http://www.issihosts.com/haveged/)

##### Swap Encryption
We want to [Encrypt the Swap](https://github.com/globaleaks/GlobaLeaks/issues/843) automatically in order to further reduce possible attacks caused by memory pressure