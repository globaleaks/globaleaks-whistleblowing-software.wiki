This guide illustrates the integration capabilities of GlobaLeaks with an existing website.


## Integration architecture
The typical use case is the one of of a media/NGO wanting to expose the platform via an existing HTTPS website.
On such a condition its recommended to setup the platform in reverse proxy under a /globaleaks path of the existing website in order to leverage the additional plausible deniability of such a setup where the whistleblower would be possibly covered by all the other visitors accessing the website.


Distributed organizations can also take advantage of such integration to facilitate/empower all of the network partners.


The following diagram illustrates the network architecture of the typical setup: 


**Source** --HTTPS--> **Public Website** --HTTPS--> **Tor2web** --Tor--> **GlobaLeaks**


Its mandatory that the **Public Website** runs a webserver (e.g.: Apache2 or NGINX) implementing HTTPS featuring a reverse proxy configuration to and must proxy to Tor2web/GlobaLeaks.
Additional guidelines on this topic are available at:
- https://github.com/globaleaks/GlobaLeaks/issues/1128
- https://github.com/globaleaks/GlobaLeaks/issues/1130)

## Integration main components
The main component that could be integrated in the website are:
* **Submission interface** (to make a new submission): **/#/submission**
* **Receipt interface** (to get back on an existing submission): **/#/receipt**

This are the main examples but the following applies in general to every URL of the application.

Each URL could be suffixed with ?embedded=true in order to embed the platform without its header/footer.

## Integration modes:
Then depending on the integration requirements the following configurations are possible:

- Plugin based integration (suggested)
- IFRAME based integration

### Plugin based integration
GlobaLeaks provides a specific Javascript plugin to be used for integration.

The platform exposes it under /js/plugin.js and it can be included like in the following example:
```
<script type="text/javascript" src="https://PublicWebsite/globaleaks/js/plugin.js"></script>
```

The plugin allow to safely load the platform as a widget by means of a function StartGlobaLeaks().

That function can be used to embed specific platform resources like in the following example:
```
<a href="javascript:startGlobaLeaks('https://PublicWebsite/globaleaks/#/submission')" style="text-decoration: none;">Blow the Whistle!</a>
```

### IFRAME based integration
**Submission interface**
````
<iframe width="100%" height="100%" frameborder="0" src="https://PublicWebsite/globaleaks/#/submission">
</iframe>
````

**Receipt interface**
````
<iframe width="100%" height="100%" frameborder="0" src="https://PublicWebsite/globaleaks/#/receipt"></iframe>
````

## GlobaLeaks Parameters
There are several parameters that the web developer can use to integrate GlobaLeaks and change it's behaviours:

### Language Selection
The integrated URL allows pre-selection of the language by means of the ```lang``` parameter like in the following example:

```
https://PublicWebsite/globaleaks/#/submission?lang='en'
```

### Context Selection
The integrated URL allows pre-selection of the submission context by means of the ```context``` parameter like in the following example:

```
https://PublicWebsite/globaleaks/#/submission?context=06cb60d2-13a4-4aa3-926f-85b64f12239d
```

Contexts's UUIDs can be read on the platform in the configuration section each context.

### Recipients Selection
The integrated URL allows pre-selection of the submission recipients by means of the ```receivers``` parameter like in the following example:
```
https://PublicWebsite/globaleaks/#/submission?context=06cb60d2-13a4-4aa3-926f-85b64f12239d&receivers=[06cb60d2-13a4-4aa3-926f-85b64f12239d,03cb60d2-13a4-43a3-926f-85b64f12232z]
Such a configuration requires the context to be specified and recipients to be selected among the ones configured for that context.re

Receivers's UUIDs can be read on the platform in the configuration section each recipient.

### Full example with all the above setting in place:
You can concatenate multiple parameters like for example:
```
https://PublicWebsite/globaleaks/#/embedded/submission?lang=en&context=06cb60d2-13a4-4aa3-926f-85b64f12239d&contexts_selectable=false&receivers=[06cb60d2-13a4-4aa3-926f-85b64f12239d,03cb60d2-13a4-43a3-926f-85b64f12232z]
```

## Tor2web settings
On the Tor2web settings those are the relevant stuff to make it working:
````
# Enable loading of images from iframe (usually disable for public tor2web servers)
**blockhotlinking = False**
````

````
# Redirection will be managed only by GlobaLeaks in the GLClient, otherwise Mixed-Content error will happens
**disable_tor_redirection = True**
````

* Embedding GlobaLeaks as a Widget into an existing web page