# Questions
### MIDP 1.0 support?
There is an experimental MIDP 1.0 version in the works, however it has not been confirmed to work on any device yet.

### Where are the direct messages and settings? (Nokia/Symbian Belle)
Press and hold for a couple of seconds on one of your servers in the server list.

# Common errors
### HTTP Error 401 or "Check your token"
Your token was written incorrectly. Check that each character is correct, paying close attention to similar characters like `I`/`l` and `O`/`0`. The token should be a series of about 70 characters, including uppercase and lowercase letters, numbers, underscores, dashes, and periods. It should not have any quotation marks or spaces.

### java.lang.SecurityException: Application not authorized to access the restricted API
Some phones branded to USA carriers don't allow network access to unsigned J2ME apps.

### java.io.IOException: -1
See [JTube FAQ](https://github.com/shinovon/JTube/blob/master/FAQ.md#symbian-s60).

### java.io.IOException: -5120
DNS error (server not found). You have either entered the API URL incorrectly or the proxy server is currently offline.

### java.io.IOException: -7334
May occur on Symbian UIQ phones - we don't know why. Check your network settings or try another network.