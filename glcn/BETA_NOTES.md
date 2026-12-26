## Beta

Versión de pruebas de OwnTV Fanart. Se instala al lado de la normal.
- 🔄 **Merged from the original OwnTV Mobile, up to v1.1.3** (thank you, ahXN00): the saved Xtream password can be shown behind an eye when editing a playlist, deleting a saved server no longer closes the app, Cast tells a lost connection apart from a stream the receiver cannot play, closing a menu by swiping no longer leaves the app unresponsive, "Choose another folder…" when a download server is offline, and the error screen names the player that failed. The core moves to **core-1.0.73** with **libmpv 2026.12.1**
- 🖼️ **Sharper upscaling on phones that can take it**: mpv's quality scalers instead of its bilinear default, on everything the weak-device tier does not catch
- 🎞️ **Dolby Vision profile 7 plays as Dolby Vision again.** A guard that came with the author's merge was dropping our video renderer, and with it the rewrite of profile 7 into 8.1, so a UHD remux quietly fell back to HDR10
- 🗣️ **Dialogue boost now works on ExoPlayer too**, not just mpv: the same three curves, as biquads over the sound ExoPlayer is already walking

- 🇵🇱 Polaco: los textos propios de la app del móvil (el resto llega con el núcleo cuando se actualice).
