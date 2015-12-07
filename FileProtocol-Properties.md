
| Key | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `filePath` | path | true | --- | The relative or absolute path where the files will be stored |
| `autoExpaned` | boolean | false | true | Use `expandPath()` on the file path property. |

    
```javascript
mail.Settings={
  protocol = {
    class = "coldbox.system.core.mail.protocols.FileProtocol",
    properties = {
        filePath = "mailspool"
    }
  }
}
```
