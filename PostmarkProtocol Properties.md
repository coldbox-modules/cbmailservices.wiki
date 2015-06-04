| Key | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| APIKey | string | true | --- | The postmark API key needed to send email out |

mailSettings={
    ```javascript
    protocol = {
    class = "coldbox.system.core.mail.protocols.PostmarkProtocol",
    properties = {
        APIKey = "YouWishYouHadIt"
    }
}
```
}
