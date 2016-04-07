Enhance your administration skill, to better investigate issues, and send more detailed reports about them.

## Change password
If you forget the admin password, but have access to the database, changing it is possible by using a script called gl-reset-password

    gl-reset-password --help

    Usage: gl-reset-password [options]

    Options:
      -h, --help            show this help message and exit
      -f DB_PATH, --file=DB_PATH
                            change password on a provided database file
                            [default: /var/globaleaks/db/glbackend-5.db]
      -v, --verbose         enable verbose output of executed commands
                            [default: False]

here is an example of usage:

    gl-reset-password --file /var/globaleaks/db/glbackend.db

    Editing DB at path /var/globaleaks/db/glbackend.db
    =================================
    ||   Your new admin password   ||
    =================================
         Username: admin
         Password: 7cJjfDJBMwp3JnBG
    =================================

## Installation issue
If you encounter an installation issue and you are not able to successfully access GlobaLeaks web interface, you should always:
- Be sure to strictly follow the [[Installation Guide]] for installation
- Be sure to satisfy the [[Technical Requirements]] for hardware and operating system version.

Having tried that, write us to support@logioshermes.org or come to irc.oftc.net #globaleaks.

## Log files

GlobaLeaks does have different kind of log files and logging priority to facilitate the debugging at various levels.

The log files are stored in the working directory (by default **/var/globaleaks**), under the "log" directory, as follows:
 * globaleaks.log - Main application log
 * twistd.log - Logging/debugging HTTP-requests and Twisted related issue
 * jsondump/ - Log of JSON I/O of each request into this directory

### GlobaLeaks Log

globaleaks.log contains the applicative log of GlobaLeaks. You can choose the working_dir using
the command line option --working-dir, and you can enhance the log verbosity using:

    --loglevel DEBUG
    --loglevel ERROR
    --loglevel INFO
    --loglevel CRITICAL (default option)

This will increase the amount of recorded detail about of the event.

**Privacy Note**: some log entries of the DEBUG and ERROR level may contain information about users
and the file. This option is likely better used only while troubleshooting and not
in production.

### Twisted Log

maybe enabled the twisted logging, using via command line the option:

    --twistd_log (or -t)

twistd.log contains the HTTP-requests, with HTTP code and time of service.
Some error information is presented also in twistd.log

This log is stored in **/var/globaleaks/log/** (or in the specified *workingdir*/log)

### JSON I/O Log

Using the option:

    --jsondump=$NUMBER_MAJOR_or_EQUAL_THAN_ZERO

Or:

    -j $NUMBER_OR_ZERO

Enables extremely verbose logging activity. Inside the directory, a different file is made for every HTTP path contacted in the REST communications, with their requests and response logged.

If $NUMBER_MAJOR_THAN_ZERO is passed to the option, specify the amount of requests/responses
that to be logged before the option deactivates.

The logs are stored in **/var/globaleaks/log/jsondump/** (or in the specified
*workingdir*/log/jsondump)

## Error reporting (via Email)

GlobaLeaks does support a method to catch all Python/Twisted language exceptions, unexpected and unhandled exception that represent
software bugs, then sending them via email as a way to pre-emptively detect issues.

By default this is enabled on GlobaLeaks 0.2 and also sends application errors to the GlobaLeaks Project.
We strongly advise changing the line for error reporting via email in settings.py.

    self.error_reporting_destmail = your_email_address@domain.com

These settings (that are not guaranteed to work), sets up a SMTP server, protected by login
and password, to send mails.

    self.error_reporting_username = smtp@address.tld
    self.error_reporting_password = mysafepassword
    self.error_reporting_server = a.smtp.server.address.tld
    self.error_reporting_port = 12345

## General overview

From the Administrator panel there are three *overview* options, they permit a general overview
of the database content and initiative usage. some anomalies may be spotted from here. The three views are: Tip usage (frequency of access, time to live, etc), Files reference
on the database and eventually inconsistency with files stored but not recorded on the database (nothing
that can happen normally, but if the database is removed from a running installation, the files related
would remain stored).

### Tip overview

  * status: is usually **first**, and means that the InternalTip has been delivered for the
    first time to the recipient.
  * creation_date: aligned with the time-zone of the server, the creation date states the time the whistleblower accessed the submission interface.
  * wb_last_access: A relative date showing if the wb has come back with the receipt
  * internalfiles: size, filename and content-type of the submitted files.
  * recipienttips: the status of users tips, **notified** means they have already
    received an email with the new Tip notification.
  * expiration_date: Time when tip, related files and comment will be deleted, (check the [customization guide] to change it, search for "timetolive")
  * context: Name of the context the submission is submitted under.
  * comments: Comments authors and timing.

### User overview

  * User: Name and link to the recipient
  * failed login: Number of failed logins since the last successful access.
  * Recipient tips: A list containing the status of the available recipient-tip (notified,
    commonly), and the notification date, if available.
  * Files and download: list of available files and the number of downloads.

### Files overview

  * Name: Original filename, interntip (ID) which belong to, date of submission and path on the disk
  * Info: Content-type declared by the whistleblowers browser.
  * Size: In byte.
  * References: Number of Recipienttips associated to that file.

## User Interface troubleshooting

When reporting an issue with the User Interface be sure to provide the following elements:

### Platform details

* The browser version

* The operating system version you are using

### Output of developer console

You should include the output (if any) of the developer console when the bug occurs. Be sure to open the developer console and then reproduce the bug.

In Chrome this can be done with:
Windows: CTRL-SHIFT-J
Mac OS X: ALT-⌘-J

In Firefox this can be done with:
Windows: CTRL-SHIFT-K
Mac OS X: ALT-⌘-K

### A screenshot

If the issue is a flaw with the user interface (i.e. something that looks wrong) please attach a screenshot.

Look here for details on [how to take a screenshot on Windows](http://www.wikihow.com/Take-a-Screenshot-in-Microsoft-Windows).

Look here for details on [how to take a screenshot on Mac OS X](http://guides.macrumors.com/Taking_Screenshots_in_Mac_OS_X)

For Linux|GNU, pressing PrtScr usually brings up a screen-capture tool.
