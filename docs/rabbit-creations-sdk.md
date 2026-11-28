# Rabbit R1 Creations SDK Summary

Reviewed from the official [`rabbit-hmi-oss/creations-sdk`](https://github.com/rabbit-hmi-oss/creations-sdk) repository on 2026-11-29. Its README says the SDK is forthcoming and points developers to `plugin-demo` for feature examples and `qr` for a self-hostable QR page. The main practical reference is [`creation-triggers.md`](creation-triggers.md).

## Runtime and design

Creations are static HTML, CSS, and JavaScript pages shown in the R1 Android WebView, not native APKs. The reference requires a 240 × 282 pixel portrait layout. Keep work optimized for limited hardware: minimize DOM updates and effects, and prefer CSS transitions and accelerated `transform`/`opacity` properties. Standard mobile web APIs can access microphone, camera, and speaker subject to WebView support and permissions.

## Device bridges

- `PluginMessageHandler.postMessage(JSON.stringify(payload))` sends messages to Rabbit. The system injects the plugin ID. `useLLM: true` requests model output; `wantsR1Response` enables spoken output and `wantsJournalEntry` opts into journal logging.
- `window.onPluginMessage(data)` receives server responses. `data.data` may contain JSON; `data.message` is a text field.
- `window.creationStorage.plain` and `.secure` provide async `getItem`, `setItem`, `removeItem`, and `clear`. Values must be Base64-encoded; storage is isolated by plugin ID. Secure storage requires Android M or newer. Missing items return `null`.
- `window.creationSensors.accelerometer` exposes `isAvailable()`, `start(callback, {frequency})`, and `stop()`. x/y/z readings are normalized between -1 and 1.
- Hardware window events: `sideClick`, `longPressStart`, `longPressEnd`, `scrollUp`, and `scrollDown`. A double side-click emits two `sideClick` events.
- `closeWebView.postMessage("")` closes the Creation. `TouchEventHandler.postMessage(JSON.stringify({type, x, y}))` simulates touch events.

## Delivery

Rabbit's [Creations page](https://www.rabbit.tech/creations) says to install creations by scanning their QR codes on the R1. The official SDK repo describes its QR tool as self-hostable. Its generator encodes a JSON object with `title`, `url`, `description`, `iconUrl`, and `themeColor`; the R1's “add via QR code” flow reads that payload. Rabbit's [current installation guide](https://www.rabbit.tech/support/article/how-to-use-r1-creations) also documents OS3-hosted creation and approval for public hosting. For third-party delivery, host the static app over HTTPS and install from its QR. Anyone with a public link can add that Creation to their own R1, so do not include secrets. USB vendor/product identification alone does not establish ADB availability.

## This project

The contact page at `https://khfg.de/contact` supplies Kai Höfig's name, mailing address, phone, email, and website. The app presents these as large, tappable contact actions sized for the R1 screen. Contact details are public page content, not credentials.

## Sources

- [Official SDK repository](https://github.com/rabbit-hmi-oss/creations-sdk)
- [SDK trigger reference](https://github.com/rabbit-hmi-oss/creations-sdk/blob/main/plugin-demo/reference/creation-triggers.md)
- [Rabbit guide to creating and installing Creations](https://www.rabbit.tech/support/article/how-to-use-r1-creations)
- [Rabbit Creations gallery and QR installation information](https://www.rabbit.tech/creations)
