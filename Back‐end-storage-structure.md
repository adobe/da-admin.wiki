This page describes the structure used by *da-admin* to store resources in R2.

### `my-org/full/path/to/resource/mypage.html`

Contains the latest version of the page in HTML. Also provides the following metadata in the `x-daamin-md` header:

| Key | Value | 
| --- | --- | 
| `id` | The ID of the page as a GUID. This ID stays constant, even if the page gets moved or renamed |
| `path` | The path to the resource, for example `/full/path/to/resource/mypage.html` |
| `timestamp` | The last modification timestamp in milliseconds since the Epoch. The value is of type string |
| `users` | A list of users that made the changes to this version of the document. The list is formatted as a JSON value inside a string, so the embedded JSON needs to have its quotes escaped. For example the following value states that this version was edited by both `bosschae@adobe.com` as well as an anonymous editor: `"[{\"email\":\"anonymous\"}, {\"bosschae@adobe.com\":\"David Bosschaert\"}]"` |
| `version` | The UUID of this version. Each version of the document gets a unique UUID |
