## WIP, to be continued.

The `/ratsd/chares` request is currently defined as:

```json
{
  "nonce": "base64urlencoded"
}
```

We anticipate that a plugin may define its custom request parameters.

```json
{
  "nonce": "base64urlencoded",

  "custom-parameters": {
    "plugin-id-1": {
      "param11name": "param11value",
      "param12name": "param12value"
    },
    "plugin-id-2": {
      "param21name": "param21value"
    }
  }
}
```

