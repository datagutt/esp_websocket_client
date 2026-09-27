# ESP WEBSOCKET CLIENT (datagutt fork)

This is espressif/esp_websocket_client from the [esp-protocols](https://github.com/espressif/esp-protocols/tree/master/components/esp_websocket_client) master branch (1.8.0 plus the PSRAM allocation options and the `cfg->host` leak fix), with two use after free fixes for cross task TLS teardown on top. Both were first carried by [koiosdigital/esp_websocket_client](https://github.com/koiosdigital/esp_websocket_client) on 1.7.0.

1. **Sender side abort deferral.** A failed send from a task other than the websocket task no longer closes the transport itself. The websocket task polls the transport with `client->lock` released, so a close from a sender freed the TLS context under a concurrent `esp_transport_poll_read()`. Senders now set a pending abort flag, and the websocket task performs the abort at the top of its locked loop.

2. **No destroy from the websocket task.** `esp_websocket_client_destroy()` ignored `stop_wait_task()` failing (which happens when it is called from the websocket task) and freed the transport under the still running task. It now returns `ESP_FAIL`. Use `esp_websocket_client_destroy_on_exit()` from the websocket task instead.

Both defects show up as PSRAM heap poisoning corruption when `CONFIG_MBEDTLS_EXTERNAL_MEM_ALLOC=y` puts the mbedtls contexts in SPIRAM.

Use it as a git dependency:

```yaml
dependencies:
  esp_websocket_client:
    git: https://github.com/datagutt/esp_websocket_client.git
    version: v1.9.1
```

[![Component Registry](https://components.espressif.com/components/espressif/esp_websocket_client/badge.svg)](https://components.espressif.com/components/espressif/esp_websocket_client)

The `esp-websocket_client` component is a managed component for `esp-idf` that contains implementation of [WebSocket protocol client](https://datatracker.ietf.org/doc/html/rfc6455) for ESP32

## Examples

Get started with example test [example](https://github.com/espressif/esp-protocols/tree/master/components/esp_websocket_client/examples):

## Documentation

* View the full [html documentation](https://docs.espressif.com/projects/esp-protocols/esp_websocket_client/docs/latest/index.html)
