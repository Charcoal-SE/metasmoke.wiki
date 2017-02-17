# Intro

<sup>**Note**: All JSON is formatted here. Where JSON is contained as a string value of a key, it is formatted. This is not the actual data sent.</sup>

1. Connect to `wss://metasmoke.erwaysoftware.com/cable`
1. When the socket is opened, you can send [subscriptions](#subscriptions)

# Messages Received from metasmoke

## Welcome

This is sent when the socket is first opened.
```json
{
  "type": "welcome"
}
```

## Confirm Subscription

This is sent when a channel has been subscribed to.
```json
{
  "type": "confirm_subscription",
  "identifier": "{
    \"channel\": \"<channel name>\",
    \"key\": \"<API Key>\"
  }",
}
```

## Ping

This is sent every 3 seconds to keep the socket alive.
`message` is the current Unix time.

```json
{
  "type": "ping",
  "message": 12345678
}
```

# Messages Sent to metasmoke

## Subscription

```json
{
  "command": "subscribe",
  "identifier": "{
    \"channel\": \"<channel>\",
    \"key\": \"<API Key>\"
  }"
}
```
### Channels

* `ApiChannel`: This is the one you probably want.  

  example:
  ```json
  {"identifier": "{\"channel\":\"ApiChannel\",\"key\":\"<metasmoke API key>\"}", "command": "subscribe"}
  ```