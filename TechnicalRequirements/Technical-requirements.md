Make sure you understand and satisfy each of these technical requirements:

## Operating System
GlobaLeaks can run on many different operating systems, and [Ubuntu Trusty Tahr 14.04 LTS](http://releases.ubuntu.com/trusty/) is officially supported.

Support for more Linux|GNU distributions is planned.

# Dependencies

Python 2.7 and AppArmor support is required. These come pre-installed in Ubuntu 14.04.

## OpenVZ Special Requirements (NAT)
GlobaLeaks uses [iptables](https://en.wikipedia.org/wiki/Iptables) to enforce [network sandboxing](https://github.com/globaleaks/GlobaLeaks/wiki/Operating-system-security#network-firewall) so full iptables support with [NAT](https://en.wikipedia.org/wiki/Network_address_translation) is needed.

Failing to meet these requirements will result in GlobaLeaks failing to install, or failing to start the network firewall.

Ask your Virtual Server provider to enable iptables/NAT support or if you manage the OpenVZ host [do it yourself](http://linuxworldweb.blogspot.it/2012/04/enable-iptable-nat-support-on-openvz.html)

If you need to install it anyway and you know what you are doing:
* before installing: set TRAVIS variable as "export TRAVIS=true"
* after installing: edit /etc/default/globaleaks and set NETWORK_SANDBOXING=0

## Server sizing

For security and resource availability, GlobaLeaks needs a dedicated server.
Depending on the [[Architecture]] you may need one or two servers to be allocated to GlobaLeaks.
The two-server architecture requires that you use different data-centres for hosting each of them.

### Minimum requirements:
- CPU    : Dual core 2.0gHz 
- RAM    : 4GB  (Does not impact the maximum file size that a node can handle in upload)
- STORAGE: 40GB Allocate more based on data retention policy and (expected) traffic.
- I/O    : 10Mbit/s (shared)

## Server security considerations

The hosting provider and physical location of GlobaLeaks instance is important. If an adversary is able to identify where it is located and it is hosted on a VPS this can lead to some risks.

If you decide to host it on a VPS there are some added risks because of [Virtual machine escapes](https://en.wikipedia.org/wiki/Virtual_machine_escape). Cases where virtual machine exploits have been carried out are known to the public [even in the hands of very sketchy companies](http://www.vupen.com/blog/20120904.Advanced_Exploitation_of_Xen_Sysret_VM_Escape_CVE-2012-0217.php).

Carefully consider the power of the kinds of adversaries you want to protection against. When in doubt go for the most secure option. For the purpose of server security, that is to **not** host GlobaLeaks on a virtual machine, but instead using **dedicated hardware**.

## Email account
GlobaLeaks makes use of email to handle tip notification. To this aim you need an email account to be used to send Tip related notifications to the recipients.
This e-mail account needs to be available and the respective SMTP server must support [SMTPS](https://en.wikipedia.org/wiki/SMTPS) or [SMTP](https://en.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol)/[TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) in order to securely manage sending of e-mail.

## Logo image
140x140 pixels in [PNG](https://en.wikipedia.org/wiki/Portable_Network_Graphics) format.
You should have someone apt at design and communication to design a logo for your node.

## Linux skills
To setup and maintain GlobaLeaks you should have basic Linux skills, practice in installing packages, upgrading, running web servers, basic debugging and analysis of email logs.

Proceed with the installation by following the [[Installation-Guide]]