# Hammxiter

Hammxiter is a TypeScript library (with a Rust/WASM core) for interacting with the WhatsApp Web API.

It is a maintained fork of [Baileys 7.x](https://github.com/WhiskeySockets/Baileys) by WhiskeySockets, republished for independent bundling and defaults. The wire protocol, public API surface (`makeWASocket`, `Browsers`, auth state, events) is identical to upstream Baileys — upstream documentation and migration guides apply:

- Docs: https://baileys.wiki
- MCP + llms.txt for AI agents: https://baileys.wiki/mcp , https://baileys.wiki/llms.txt

## Install

```bash
npm install hammxiter
```

## Quick start

```ts
import makeWASocket, { useMultiFileAuthState, Browsers } from 'hammxiter'

const { state, saveCreds } = await useMultiFileAuthState('auth_info')

const sock = makeWASocket({
	browser: Browsers.hammxiter('Chrome'),
	auth: state,
	printQRInTerminal: true
})

sock.ev.on('creds.update', saveCreds)
sock.ev.on('messages.upsert', ({ messages }) => {
	// your handler
})
```

Full documentation, including migration from Baileys-based projects, follows upstream at https://baileys.wiki (v7 guides).

## Attribution

Built on top of [Baileys](https://github.com/WhiskeySockets/Baileys), MIT licensed — all protocol-level work by the WhiskeySockets contributors: Rajeh Taher ([@purpshell](https://github.com/purpshell)) and the maintainers. Docs and protocol references remain at [baileys.wiki](https://baileys.wiki).

## Disclaimer

> **Caution:** This project is not affiliated, associated, authorized, endorsed by, or in any way officially connected with WhatsApp or any of its subsidiaries or its affiliates.
> The official WhatsApp website can be found at whatsapp.com. "WhatsApp" as well as related names, marks, emblems and images are registered trademarks of their respective owners.
>
> The maintainers of Hammxiter do not in any way condone the use of this application in practices that violate the Terms of Service of WhatsApp. The maintainers of this application call upon the personal responsibility of its users to use this application in a fair way, as it is intended to be used.
> Use at your own discretion. Do not spam people with this. We discourage any stalkerware, bulk or automated messaging usage.

## License

Copyright (c) 2026 Rajeh Taher/WhiskeySockets
Copyright (c) 2026 fanzadigital (Hammxiter fork)

Licensed under the MIT License.
