This guide illustrates the ways in which GlobaLeaks can be integrated into an existing website.


## Integration Architecture

Usually a media organization or an NGO wants to make the platform available through an existing HTTPS website. A key advantage of integrating GlobaLeaks into an HTTPS website is that it lets organizational partners present a shared, unified, and collaborative initiative to the public.


When using an existing HTTPS website with GlobaLeaks, we recommend that the GlobaLeaks platform and Tor2Web – the service which makes globaleaks accessible – be setup as a reverse proxy on a path like `/globaleaks`. Using a reverse proxy over HTTPS through the existing website improves the safety of whistleblowers because it lets them blend in with other users who are just visiting the website. This gives a whistleblower plausible deniability at the network level as well at the human level.

The following diagram illustrates the network architecture of the typical setup: 


**Source** --HTTPS--> **Public Website** --HTTPS--> **Tor2web** --Tor--> **GlobaLeaks**


It is mandatory that the **Public Website** runs a webserver (e.g.: Apache2 or NGINX) that uses HTTPS with a reverse proxy configuration that proxies requests to Tor2web/GlobaLeaks. 

Additional guidelines on this topic are available at:
- https://github.com/globaleaks/GlobaLeaks/issues/1128
- https://github.com/globaleaks/GlobaLeaks/issues/1130)

## The Main Components to Integrate
There are two main components that need to be integrated into an initiative's website. They are:

* The **Submission interface** (this lets a whistleblower make a new submission): **/#/submission**
* The **Receipt interface** (this lets a whistleblower interact with an existing submission): **/#/receipt**

These are the main examples which are typically required. In general though, every URL in GlobaLeaks can be embedded on the host's website. If a GlobaLeaks URL is suffixed with `?embedded=true` its header and footer is removed and it becomes embeddable on a page. 

## Integration modes:
Then depending on the integration requirements the following configurations are possible:

- Plugin based integration (suggested)
- IFRAME based integration

### Plugin based integration
GlobaLeaks provides a specific Javascript plugin to be used for integration. The platform makes it available at `/js/plugin.js`. 

The plugin can be included on the host's website with a script tag like:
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

## GlobaLeaks parameters
There are several parameters that the web developer can use to integrate GlobaLeaks and change it's behaviours:

### Language selection
The integrated URL allows pre-selection of the language by means of the ```lang``` parameter like in the following example:

```
https://PublicWebsite/globaleaks/#/submission?lang=en
```

### Context selection
The integrated URL allows pre-selection of the submission context by means of the ```context``` parameter like in the following example:

```
https://PublicWebsite/globaleaks/#/submission?context=06cb60d2-13a4-4aa3-926f-85b64f12239d
```

Contexts's UUIDs can be read on the platform in the configuration section each context.

### Recipients selection
The integrated URL allows pre-selection of the submission recipients by means of the ```receivers``` parameter like in the following example:
```
https://PublicWebsite/globaleaks/#/submission?context=06cb60d2-13a4-4aa3-926f-85b64f12239d&receivers=["06cb60d2-13a4-4aa3-926f-85b64f12239d","03cb60d2-13a4-43a3-926f-85b64f12232z"]
```

Such a configuration requires the context to be specified and recipients to be selected among the ones configured for that context.

Receivers's UUIDs can be read on the platform in the configuration section each recipient.