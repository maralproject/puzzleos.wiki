## Overview
PuzzleOS has support for sending email from your server or by SMTP relayer, thanks to PHPMailer library.

In order to send email correctly, and make sure your mail is not getting into Junk or rejected, you need to setup `DKIM`,`SPF`, and send proper email with proper formatting by sending from `Mailer` class instead of using `mail()`.

## Getting your server ready (Unix-like OS)
In this section, we will setup your server to send email. (Yes! Your server will send email by itself for the first time!)

1. At **Administrator** page, under **Email Option** section, make sure that you've set the **Sender Email**, and the  **Sender Name**.
2. Setting `postfix`.

   Postfix is an application that bundled with Linux to send email over SMTP, and has already **enabled by default**. All you need to do, is configuring `postfix` to send email with TLS/SSL encryption. [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-postfix-as-a-send-only-smtp-server-on-ubuntu-14-04) have great article for that.

3. Setting `SPF` records. 

   When email services like **Gmail**, or **Yahoo! Mail** receive email from **@yourdomain.com** from your server, they will ask your domain as the verificator before delivering this email to their user, is this server is a permitted sender?

    In order to set up `SPF`, you **must** have access to change your domain records, and you **must** have a static IP on your server. Then, insert `TXT` record in your domain `yourdomain.com.       59  IN  TXT   "v=spf1 +a +mx +ip4:1.2.3.4 ~all"` (change 1.2.3.4 to your server's IP). [ClouDNS](https://www.cloudns.net/blog/what-is-spf-record/) have a great article for that. After setting up SPF, you can test it in [here](http://www.appmaildev.com/en/spf) by sending test email to their inbox from **Administrator** page.

4. Setting `DKIM`.

    DKIM is just a small identifier key that inserted in to your email (More in [here](https://www.emailonacid.com/blog/article/email-development/what_is_dkim_everything_you_need_to_know_about_digital_signatures/)). In order to set up `DKIM`, you **must** have access to change your domain records. 

    To get started, Let's generate our **Private** and **Public** keys. Open [this file](https://github.com/PHPMailer/PHPMailer/blob/master/examples/DKIM_gen_keys.phps), modify it, change `$selector` to `"mail"`, then run this PHP file from console `$ php DKIM_gen_keys.php`.

    Then, keep the generated **Private** key safe on your server. We'll need it later.

    Next, you **must** add another `TXT` record on your domain  `mail._domain.yourdomain.com.       59  IN  TXT   "v=DKIM1; k=rsa; p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADC..."`. Follow instruction from PHP console.

    Last, to make sure PuzzleOS insert DKIM on every mail that is sent, write this code below before creating `Mailer` instance, or to make it convenience, you can write `Application` that have service to run code above in PuzzleOS.
```php
<?php
/* Defining the DKIM Setting */
define("__POSDKIM",1);
define("__POSDKIM_DOMAIN","yourdomain.com"); //Replace with your domain
define("__POSDKIM_PEM","/absolute/path/to/your/private.key");
define("__POSDKIM_SELECTOR","mail");
define("__POSDKIM_PASS","");
define("__POSDKIM",1);
?>
```

5. Setting `DMARC`
   
    DMARC is another `TXT` record that show how to handle failed `DKIM` or `SPF`. To get started, you **MUST** have access to your domain.

    Generate your own `DMARC` by using [this tool](https://www.unlocktheinbox.com/dmarcwizard/), then add the `TXT` record to your domain. Follow instruction from this tool.

6. Enjoy! You have your own bulk mail sender!
    **Keep in mind**, you **MUST** keep your IP reputation good. How? By not sending massive email perday. Try to start sending max. 5 emails per day to any user in **gmail.com** or **yahoo.com**, and make sure their user move your mail as **NOT SPAM**.

    Or, you can create like 10 accounts on **gmail.com**/**yahoo.com**, or ask your friend to receive your emails per day, and move your email as **NOT SPAM**. Do this in about a month, and you can get a reputable IP.

## Writing Applications
(Coming soon, open for public)