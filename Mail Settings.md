You will register a mailsettings structure in your [ConfigurationCFC ](http://wiki.coldbox.org/wiki/ConfigurationCFC.cfm)to allow you to setup any key that corresponds to the cfmail tag to use as defaults and also to choose the delivery protocol of mails.

| Key | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| protocol | structure | false | *{class="coldbox.system.core.mail.protocols.CFMailProtocol",properties={}* | Allows you to define the path to the mail protocol to use when sending email. Great for switching in tiers or just using an abstraction to send emails out. Valid keys are class and properties |
| server | numeric or string | false | --- | The mail server address  |
| username | numeric or string | false | --- | The mail server address  |
| password | list | false | --- | The password |
| post | numeric | false | 25 | The port of the mail server |

```javascript
//Mailsettings
mailSettings = {
    server = "mail.mydomain.com",
    username = "lui@mydomain.com",
    password = "YouRock",
    port = 25
};
```
> **IMPORTANT** You can have default values for ANY of the cfmail tag attributes via the configuration element keys and they will be added to the mail payload object for you. This is a great way to define default mailing attributes or custom ones. 