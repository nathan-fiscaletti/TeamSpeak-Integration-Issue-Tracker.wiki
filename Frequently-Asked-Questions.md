* **Why am I getting `server is not a ts3 intsance`?**

   1. Have you ensured that your forums are using the `serveradmin` query admin that is created by your server? You do not manually create this query admin.
   2. Have you ensured that the OUTBOUND IP that your forums are using is whitelisted in your query whitelist text file on your teamspeak server? If not, after you add it, make sure you restart your teamspeak server (or allow it up to 15m for the changes to take affect automatically)