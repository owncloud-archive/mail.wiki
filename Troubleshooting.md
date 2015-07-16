Gmail
=====

In case you are facing issues in accessing your Gmail account you can use https://accounts.google.com/DisplayUnlockCaptcha to unlock your account.

Outlook.com
===========

In case you are facing issues in accessing your Outlook.com account, you can try to enable the 'Two-Factor Verification' (https://account.live.com/proofs/Manage) and setup an app password (https://account.live.com/proofs/AppPassword), which you then use for the ownCloud mail app.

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

Dovecot
=======
If your dovecot prefixes all folders with INBOX.* oC Mail does not work correcty. 

Check it here:
```
/etc/dovecot/dovecot.conf
namespace inbox {
        separator = .
        # prefix = INBOX.
        prefix =
        inbox = yes
        type = private
}
```

