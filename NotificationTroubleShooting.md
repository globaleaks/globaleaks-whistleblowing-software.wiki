This page contain all the tips and tricks related to the troubleshooting of problem for the notifications sent by GlobaLeaks software.


# Google
In order to make use of the Gmail Account basically you should do three basic steps:

1. Create a new Gmail account dedicated to GlobaLeaks
2. Apply a special configuration to this new account
3. Configure GlobaLeaks with the right Gmail settings.

To easily do this, follow this step-by-step guide:

## Create a dedicated account on gmail
1. open https://accounts.google.com/SignUp
2. create your account by signing gmail form.

## Properly configure your Gmail account
In order to make use of the Gmail Account google require sa special setting to be relaxed.
To to that:

1. log in on your at https://www.gmail.com
2. being logged visit the page: https://www.google.com/settings/security/lesssecureapps
3. Choose “Allow” to let less secure apps access your Google account. 

Don't be worried of what Google says in generaly about this "less secure apps"; this is in fact a particular setting that affects normal Gmail behaviour but it has no relevance with GlobaLeaks.

## Properly configure your GlobaLeaks account with the right SMTP settings:
1. open your globaleaks instance
2. login as administrato
3. go to page /#/admin/mail
4. type in the following settings:

Settings 

    Username your gmail account password
    Password: your gmail account password
    SMTP server address: smtp.gmail.com
    SMTP server port: 587
    Transport Security: SMTP/TLS
