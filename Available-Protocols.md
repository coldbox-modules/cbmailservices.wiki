## Mail Protocols

The mail services can send mail via different protocols.  The available protocols are:

* `CFMailProtocol`
* `FileProtocol`
* `PostmarkProtocol`

You register the protocols in the `mailsettings` via the `protocol` structure:

```js
// FileProtocol
protocol = {
    class = "cbmailservices.models.protocols.FileProtocol",
    properties = {
        filePath = "logs",
        autoExpand = true
    }
}

// PostMark
protocol = {
    class = "cbmailservices.models.protocols.PostmarkProtocol",
    properties = {
        APIKey = ""
    }
}
```

The `CFMailProtocol` properties are the same as the `cfmail` tag, you can view them here http://cfdocs.org/cfmail
