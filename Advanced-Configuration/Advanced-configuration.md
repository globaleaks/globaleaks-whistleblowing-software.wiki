Tweak advanced settings here:

* [Init Script Settings](https://github.com/globaleaks/GlobaLeaks/wiki/Advanced-configuration#init-script-settings)
* [GlobaLeaks Widget](https://github.com/globaleaks/GlobaLeaks/wiki/Advanced-configuration#globaleaks-widget)
* [Cover Traffic Widget](https://github.com/globaleaks/GlobaLeaks/wiki/Advanced-configuration#globaleaks-widget)
* [Custom homepage](https://github.com/globaleaks/GlobaLeaks/wiki/Advanced-configuration#custom-homepage)

## Init Script Settings
### Data Settings
Where all the GlobaLeaks data (database, files, logs, Tor HS key) is written to.

```
# WORKING_DIR
#   must be configured with the daemon working directory
WORKING_DIR=/var/globaleaks/
```

### System Settings
Many system settings related to the environment and technical parameters with which GlobaLeaks is run.

```
# USER = [user_name]
#   Permits configuration of the USER privileges of the GlobaLeaks process
USER=globaleaks

# GROUP = [group_name]
#   Permits configuration of the privileges of the GlobaLeaks process
GROUP=globaleaks

# LISTENINGPORT = [port_number]
#   Set up a port the GlobaLeaks process binds to
LISTENING_PORT=8082
```

### Virtualhost

Virtual hosts GlobaLeaks respond to (other than TorHS) .

Used when exposing GlobaLeaks to the local network (LAN) (for example local IPs such as 192.168.x.x).

Be mindful of also tweaking the firewall configuration.

```
# HOST = [ip_address, hostname, other_hostname]
#   Permits configuration of a list of hosts GlobaLeaks will be reachable on.
HOSTS_LIST=127.0.0.1,localhost
```


### Network Sandboxing
Enable or disable network sandboxing (to prevent leaks outside Tor)

```
# NETWORKSANDBOX = 0/1
#   permits enabling network sandboxing; requires iptables
NETWORK_SANDBOXING=1
```

### Firewall
Enable a strict firewall to allow, by default, only connection from localhost to localhost (Tor).

To be used if you are exposing GlobaLeaks to the LAN (for example on local IPs such as 192.168.x.x).

Please keep in mind to tweak also Virtualhost configuration.

If you need to open up your node to be reachable from an internal network or internet, you should at the same time tweak ALLOWED_DST_IP, ALLOWED_SRC_IP and HOSTS_LIST .

```
# ALLOWED_DST_IP = ( ip_address1,  ip_address2, ... )
#   permits to configure a list of ip address used for outbound connections
ALLOWED_SRC_IP=( 127.0.0.1 )

# ALLOWED_SRC_IP = ( ip_address1,  ip_address2, ... )
#   permits to configure a list of ip address used for inbound connections
ALLOWED_DST_IP=( 127.0.0.1 )
```

### Tor integration
Technical parameters for strict integration with Tor.

```
# TORSOCKSPORT = [port_number]
#   Permits configuration of a Tor Sock Port for outbound connections
TORSOCKSPORT=9050

# TORTRANSPORT = [port_number]
#   Permits configuration of a Tor Trans Port for outbound connections
TORTRANSPORT=9040

# TORDNSPORT = [port_number]
#   Permits configuration of a Tor DNS Port for outbound connections
TORDNSPORT=5353
```

## Tor and Internet exposition 
Parameter used to specify the Tor Hidden Service (enabled by default)

```
# TOR_DIR
#   this contains the Tor hidden service directory
TOR_DIR=/var/globaleaks/torhs/
```

This parameter specifies from where the Tor hidden service hostname is fetched. The hidden service address is refreshed every time this address changes (and updates the database value, used in notification URLs). 
If the public website (commonly the tor2web version of the HS) is not configured, a Tor2Web URL is generated using the proxy services of **onion.to**

If the public website is already configured, it is never replaced. Therefore a dedicated public site can be configured without being replaced.

### Reverse Proxy Hack
GlobaLeaks easily support a reverse proxy configuration in which the platform is exposed on an existing domain below a specific subpath: e.g. ```/whistleblowing```.

All the configuration is generally specific to the proxy server adopted and generally no issue should exist.

To solve the most common failures in the proxy servers, the platform allows also the configuration of a prefix on which the platform will answer.
```
API_PREFIX=/whistleblowing
```

## GlobaLeaks widget
Under various circumstances it may be necessary to open GlobaLeaks from an existing website. In such situations it is useful to exploit iframe capabilities in order to prevent user access from being logged to browser history. To this aim, the following widget has been designed.
To make use of it you need to embed a simple JavaScript on your page and then include (and style as you prefer) a link that when clicked will run GlobaLeaks inside an iframed page.

The code snippet to deploy is:
```
<script type="text/javascript">
function globaleaks(url) {
    document.body.style.margin = "0";
    document.body.style.padding = "0";
    document.body.style.height = "100%";
    document.body.style.border =  "none";
    document.body.innerHTML='' +
        '<iframe src="' + url + '" height="100%" width="100%" frameBorder="0" style="overflow-y: auto; overflow-x: hidden;">' +
        '    Your browser does not support inline frames.' +
        '</iframe>';
}
</script>
```

Then from the existing initiative site you will be able to include a link like the following:
```
<a href="javascript:globaleaks('https://www.globaleaks.org')">Blow the Whistle!</a>
```

## Cover traffic widget

It is possible to generate cover traffic to your GlobaLeaks node by embedding a widget on various websites.

It shall be loaded as an iframe and every visitor to your site will load it and perform randomly delayed requests with random payload size to your tor2web node.

The code snippet to deploy it is: 

```
<iframe src="https://myleaksite.tor2web.org/antanistaticmap/decoy.html"></iframe>
```

## Custom homepage

While not recommended it is also possible to upload your own custom html for the application to load when a user lands on https://yourdomain.com/. The setting can be accessed from Admin > General Settings > File Customization. The custom html must contain the necessary angular directives to build interact with the "HomePageCtrl". The default home page html as of 28/09/2017 is simple enough.

```html
        <div id="BodyDefault" data-ng-if="!Utils.isHomepage() || !node.homepage" data-ng-class="Utils.classExtension()">
          <div id="PrivacyBadgeBox" data-ng-if="Utils.showPrivacyBadge()" data-ng-include="'views/partials/privacybadge.html'"></div>
          <div id="HeaderBox" data-ng-if="!embedded" data-ng-include="'views/partials/header.html'"></div>
          <div id="MessagesConsoleBox" data-ng-include="'views/partials/messageconsole.html'"></div>
           <div id="ContentBox" class="container-fluid">
            <a id="top"></a>
            <div data-ng-view=""></div>
          </div>
           <div id="FooterBox" data-ng-if="!embedded" data-ng-include="'views/partials/footer.html'"></div>
        </div>
```
[Source](https://github.com/globaleaks/GlobaLeaks/blob/v2.72.4/client/app/index.html#L161-L172)
