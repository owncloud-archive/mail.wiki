Gmail
=====

In case you are facing issues in accessing your Gmail account you can use https://accounts.google.com/DisplayUnlockCaptcha to unlock your account.

IMAP Server errors
==================

To debug IMAP errors, Horde provides an easy and convenient way to log the server/client communication into a file. To enable logging, you have to add
```
'debug' => '/tmp/horde',
```
to the constructor parameters of ```Horde_Imap_Client_Socket``` inside ```lib/account.php```, so it looks like the following

    $this->client = new \Horde_Imap_Client_Socket(
	array(
	    'username' => $user,
	    'password' => $password,
            'hostspec' => $host,
            'port' => $port,
            'secure' => $ssl_mode,
            'debug' => '/tmp/horde',
            'timeout' => 20,
     ));

This way you can debug errors even if you use SSL/TLS connections.