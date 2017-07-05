# GlobaLeaks Framework Architecture

The GlobaLeaks framework enables everyone, even if not technically skilled, to set up whistleblowing platforms.

The following text contains terms also described in [GlobaLeaks Glossary] (https://github.com/globaleaks/GlobaLeaks/wiki/Glossary).

The main characteristics GL is based on are: flexibility, security and privacy.

GL is enough flexible to fit most use cases having different security requirements, and is extendable and easily upgraded by pluggable additions, called plugins.

Users who submit materials are the whistleblowers, and users receiving the submitted materials are the recipients.
A submission is composed by Fields and Files.
When a submission enter the software, the backend instantiates one submission for each recipient; it also generates an additional private submission for the whistleblower.
Submissions have a limited lifetime, during which, the initiative stores the submitted Files.

## Workflow

A whistleblower selects a context and start a submission, by completing the fields and uploading files.
The resulting data is then transformed in a submission.
The software crafts a receipt which is served to the the whistleblower, in to be able to follow up their Submission. In fact, the receipt works like a password, allowing the whistleblower to access the submission, to upload new files related to it and write and read Comments.
All the recipients configured for the specific context receive a notification about the new submission, and they can download the files associated to the it. Recipients can also write comments in the submission, that will be visible to all the elements accessing to the same submission.

## backend/

This component exposes an HTTP API interface that enables communication between whistleblowers and recipients.

Here reside the logic for handling new submissions from whistleblowers, the notification of such submission to the recipients and the interaction between recipients and whistleblowers.
Such HTTP API give access Node Administrators to the configuration of the GL node.

The backend will make available such server as a Tor Hidden Service and will communicate only through Tor, guaranteeing location anonymity of the exposed service.

The backend exposes a REST interface that allows applications to interact with it.
The functionality of Submission, submission page, administrative services, overview services, notification settings.
The backend should be flexible enough to properly run also if some components are removed (e.g., if a Notification or Delivery component is disabled).

## client/

This is the client interface to GlobaLeaks. It is a client side web application that talks to the backend via HTTP requests. This is the user interface available for whistleblowers, recipients and administrators interacting with GlobaLeaks.

# GlobaLeaks Elements

## Node

A Node is the instance.  
Three different user roles exist for an initiative: the whistleblowers, recipients and admin.

Node duties are the following:
* exposing a RESTfull interface
* waiting for Submissions of some material by some user
* further notifying the submission to configured recipients.

## Contexts

A Node can serve one or more contexts. A context represents the logical description of the topic managed by the recipients. Every context has different internal configurations, associated statistics, and a list of recipients. Usually the admin chooses a context (e.g., "corruption in Gotham city" or "environmental pollution in Atlantis"), provides a description that identifies the initiative, configures the expected data format (a combo like: "headline-description-location-date", defines if a submissions requires a file attachment, and configures the list of recipients. The admin also sets some properties for the context, like the notification method available to recipients, the expiration time for the submission, and the kind of data/files expected.

## User Roles and Types

### Whistleblower

Also known as **source**, is the person running a GlobaLeaks client and having some data to submit in an appropriate Context. A whistleblower performs a Submission by compiling a Form including all the required data and eventually
attaching some evidence files. Once the Submission is completed, the whistleblower receives a
Receipt that can be used to access the submission to further modify and update it. The
interface provided by the backend to the whistleblower to update and modify the submission
is called submissions, and it enables the whistleblower to interact (anonymously) with its recipients
by permitting communication by means of submission comments.

### NodeAdmin

The NodeAdmin is responsible for the maintenance and control of the Node.

It manage the service in the Linux system where it run, and manage the application using the Node Administrative interface.

### Recipient

Recipient is the final stage of the submission process. It would be either someone competent and skilled about whistleblowing or just a knowledgable person interested in the context; it depends on the working model of the respective initiative.

A recipient gets communication about the presence of a new submission available on the Node and ready to be consulted. This communication is called Notification, and if the submission is locally delivered, the recipient using a GlobaLeaks client can read the submission.
Through his personal submission, a recipient can comment on submitted material. The comments are available in the submission, for the whistleblower and for the recipients related to it, this action may helps collaborative review and feedback exchange about the submitted info. 

A recipient uses the client to access the initiative and their preferences page. 

We believe it is important to choose a recipient recognised for their knowledge about the context.

## Submission

This interface enables a client to load a submission onto the
GL node. Through this component the client application learns
what fields are supported by a Node and its properties.

The submission system has anti-spam features allowing to configure a CAPTCHA-protection
that is activated once a certain submission/time threshold is reached.

Every context has defined some input fields (like a WEB FORM input), are the fields expected to be filled in the submission procedure, and those fields aim to extract at best the whistleblower's information.

## Receipt

Is a secret possessed by the Whistleblower that enables him to access the submission. It is needed 
whenever the whistleblower wants to modify or update the submission material or anonymously interact with recipients. A receipt is automatically generated by the Node upon submission and rendered to the whistleblower.

A receipt is generated with safe random source and the format is specify by a *reverse
regular expression*.

## Fields

This is the contextual data associated with a submission.
Fields are provided through an API that enables the client to render them with a name and a
description. Clients can optionally provide an additional Field with a submission identifier
client-side generated during the Files upload phase.

## Submission

This is the page that keeps track of a whistelblower's submission. It enables both recipients and whistleblowers to access a submission that is present in a Node. This interface will return the list of Fields with their values.

This interface allows the recipient to comment the submission fields and to download the uploaded files by the whistleblower. Every recipient has one personal submission, expressed by a "GlobaLeaks unique string" (GUS), a random token generated by the Node and possessed by the recipient. The GUS enables its possessor to access and identify their true self to the Node. Submissions expire after a certain defined time; this time is configurable in the context.

## Comments

Each submission also has a comment board that allows secure communication between recipients and the whistleblowers. Recipients can use this to get extra information on the submission and ask the whistelblower to upload new material.

Comments contain the name of the author (recipient name, or the more generic "whistleblower")

# Node Settings

An Administrator configure using the web interface: Node texts, capabilities, contexts, recipients and notification settings.

## Node Texts

The text configurable by the Admin interface are:

  * Node Name (used in the notification template, and in every page)
  * Node Description (used in the starting page)

Other texts represented in the UI are written in the HTML pages of the webapp, therefore, need to update the client code to customize them. 

## Capabilities

The capabilities at the moment are not explored in the Admin configuration page, but only
with a [low level modification of the settings.py](https://github.com/globaleaks/GlobaLeaks/wiki/Advanced-configuration) the
security capabilities can be changed, and some static values like the time to live of an incomplete submission, of a submission, and the maximum available size of a file upload.

## Contexts

Contexts represent the *topics* managed by the Node, and need to be present one or more
Context for a Node, to permit submission.

Contexts are defined by a name, a description and a list of recipients. 

## Recipients

Recipients are the users present in the node, they can be associated to one or more
context,receive notification, and login in to the Node in order to check their available submissions.

## Notification settings

Notification is the procedure of notifying a recipient that a new submission is available.
The update of the submission status may also be notified (new comment, new folder, submission soon to expire,
etc).
Notification by default is an email, so to support this, the node administrator need to configure a SMTP server with a username and password in the notification module.
Every notification module may support different communication systems.

Node Administrator can configure the mail templates, using appropriate keyword.

The notification, are send anonymously using Tor, and optionally may be encrypted with the
public key of the recipient.

The keyword available are described in the [Customization Guide(https://github.com/globaleaks/GlobaLeaks/wiki/Customization-guide/), and they permit the assembling of email contents.

# Network interactions

## GlobaLeaks Node

This is the machine that is running the globaleaks backend software. Such machine will be exposed to the internet as a Tor Hidden Service and all outgoing connections will be proxyed over Tor. This means that this server will have location anonymity.

It will be the responsibility of such machine to process the incoming submissions from whistleblowers and notify the recipients of said submissions.

The submitted data will be stored on this node for a configurable amount of time.

## Tor2web Node

A user of GlobaLeaks interested in being anonymous will access it through its Tor Hidden Service address. The person running a GlobaLeaks node can optionally setup their own Tor2web instance or use the publicly available tor2web nodes.

If you decide to run your own instance you will need to acquire an SSL certificate.

The user of GlobaLeaks that accesses it through a tor2web node will not be anonymous, unless they are protecting themselves through other means. This means that the Tor2web node knows the IP address of the client.

## Public Website

This is the public website of the initiative. It will be through such website that the whistleblower will discover of the initiative, get directions on how to stay safe and get delivered a copy of the globaleaks client software.