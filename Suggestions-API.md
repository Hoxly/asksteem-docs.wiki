The AskSteem API provides a `suggestions` endpoint that returns suggested search queries based on popularity. It only takes one parameter called `term`.

For example:
`https://api.asksteem.com/suggestions?term=asksteem`

Returns:
```json
["asksteem", "asksteem search engine", "asksteem api", "asksteem logo", "asksteem login"]
```