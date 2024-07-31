This page describes the settings shown in the initial login screen.

If you've already logged in and want to change your login settings, select `Log out` from the app's main menu. *(beta builds only)*

## Use Wi-Fi *(BlackBerry only)*
Compatibility measure for J2ME HTTP implementations used by BlackBerry devices. If enabled, BlackBerry-specific URL parameters `;deviceside=true;interface=wifi` are added to the end of every URL accessed by the client.

## API URL
Proxy URL used for interfacing with the Discord HTTP API. The official/default proxy URL is `http://146.59.80.3`.

If your device's Java implementation supports TLS 1.2 (e.g. J2ME Loader and other emulators), you can use `https://discord.com` as the API URL, effectively disabling the use of a proxy. Due to J2ME HTTP limitations, doing this means file uploading and message editing/deleting are not available.

## CDN URL
Proxy URL used for Discord CDN (content delivery network), used for loading file attachments in the browser. The default is `http://146.59.80.3:8080`.

If your device's built-in web browser supports TLS 1.2, you can use `https://cdn.discordapp.com`.

Note that this does not affect image attachment previews shown in the app itself, as those are directly loaded from Discord's own *media proxy*, `http://media.discordapp.net`. The Discord media proxy is separate from the Discord CDN, and supports non-secure HTTP.

## Use gateway
Enables or disables the gateway (WebSocket) connection. Enabling the gateway allows live message updates and nickname colors to be shown, and is required for certain features, like inserting mentions/pings into your messages *(beta builds only)*. 

## Gateway URL
Proxy URL used for Discord gateway connection. The default is `socket://146.59.80.3:8081`. Direct connections without a proxy are not possible, because J2ME does not natively support WebSockets. The gateway proxy converts WebSocket traffic to TCP socket traffic.

## Token
Authentication token used for communicating with Discord's APIs, required by most (if not all) third-party clients. This can be thought of as a password, but it allows direct access to your account, entirely bypassing two-factor authentication. Never share or show your token to anyone.

The token is not directly visible from Discord's official clients, and must be extracted using the browser's developer tools. Search "how to find my discord token" for help.

The token can also be 'injected' into the application by editing the app's manifest (or JAD file, if your phone requires one). Insert a new line into the manifest or JAD file in the form of: `Token: (your token here)`. The manifest can be found by opening/extracting the JAR (it is just a ZIP file) and going into the META-INF folder. After editing the manifest, repack the app's files into a new ZIP, and rename it to use a `.jar` file extension.