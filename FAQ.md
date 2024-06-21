# Questions
### MIDP 1.0 support?
There is an experimental MIDP 1.0 version in the works. It is not available for download, as it does not work on the vast majority of devices yet.

# Common errors
### DNS errors
* **java.io.IOException: -5120** (Symbian)
* **net.rim.device.cldc.io.dns.DNSException: DNS error** (BlackBerry)

The server was not found. You have either entered the API URL incorrectly or the proxy server is currently offline. If the server is down and your phone supports Wi-Fi, you can host your own private proxy server (see tutorials for [HTTP](https://github.com/gtrxAC/discord-j2me/tree/main/proxy) and [gateway](https://github.com/gtrxAC/discord-j2me-server)).

### Token errors
* **HTTP Error 401**
* **Check your token**
* **Gateway error. Message: Authentication failed.**

Your token was written incorrectly. Check that each character is correct, paying close attention to similar characters like `I`/`l` and `O`/`0`. The token should be a series of about 70 characters, including uppercase and lowercase letters, numbers, underscores, dashes, and periods. It should not have any quotation marks or spaces.

If you're sure the token is correct, you can try a different account, changing your account password (regenerates your token), or trying on a different phone.

### java.lang.SecurityException: Application not authorized to access the restricted API
Some phones branded to USA carriers don't allow network access to unsigned J2ME apps.

### java.io.IOException: -1
See [JTube FAQ](https://github.com/shinovon/JTube/blob/master/FAQ.md#symbian-s60).

### java.io.IOException: -18
Driver failure. Reboot your phone or update your firmware.

### java.io.IOException: -7334
Symbian UIQ 3.x phones are currently not supported. UIQ 3 phones [don't like request headers](https://stackoverflow.com/questions/1361509/j2me-error-opening-stream-java-io-ioexception-7334), meaning the token cannot be supplied to the server until a workaround has been implemented.

### java.lang.Exception: Invalid Form Body
Go to the app's settings and change the message load count to a positive number.

### Gateway error: java.lang.SecurityException: Permission = javax.microedition.io.Connector.socket
May occur on Symbian S60 phones. Set network access point for Discord in the application manager.

### Gateway error: java.lang.IOException: set option was failed.
Socket connections are not supported on some low-end Samsung phones. Turn off 'Use gateway'.