* **Why am I getting `server is not a ts3 intsance`?**

   1. Have you ensured that your forums are using the `serveradmin` query admin that is created by your server? You do not manually create this query admin.
   2. Have you ensured that the OUTBOUND IP that your forums are using is whitelisted in your query whitelist text file on your teamspeak server? If not, after you add it, make sure you restart your teamspeak server (or allow it up to 15m for the changes to take affect automatically)

* **Why am I getting an error that says `Call to undefined function IPS\ts3integration\TsAdmin\socket_create()`?**

    You need to install the [Socket PHP Extension](http://www.php.net/manual/en/sockets.installation.php) to use this application. Detailed information on how to do so can be found [here](https://stackoverflow.com/a/1361937/1720829)

