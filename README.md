# QCDE connection test

Checks that two browsers can connect peer-to-peer over WebRTC, as groundwork for
browser multiplayer in a web port of Quake Champions: Doom Edition.

Open the page, click **Host a test room**, and share the link. Connection details
pass through public Nostr relays or BitTorrent trackers (via the vendored
[Trystero](https://github.com/dmotz/trystero), MIT), encrypted with the room code.
