The http plugin implements URI masking with basic (SSL only) and digest authentication.
In simple terms if a URI request matches a Protected regex mask UServer will send an authentication challenge.    


# Configuration
URI masks can be used for both individual resources or paths, for example a digest system with two user levels students and staff:

    http {
        DIGEST_AUTHENTICATION yes
        URI_PROTECTED_MASK  /staff/*|/students/*
        # URI_PROTECTED_ALLOWED_IP   list of comma separated client address for IP-based access control (IPADDR[/MASK])
    }

In order for a user to be authenticated they must respond with a username and password matching those stored in staff.htpasswd for (userser_ssl) basic authentication or staff.htdigest for (userser_tcp) digest authentication.

    $DOCUMENT_ROOT/../staff.htdigest
    $DOCUMENT_ROOT/../students.htdigest

The files can be generated with [htpasswd](https://httpd.apache.org/docs/current/programs/htpasswd.html) and [htdigest](https://httpd.apache.org/docs/2.4/programs/htdigest.html) respectively.
Note that the realm is Hard Coded to 'Protected Area' therefore the htdigest command will be :

    htdigest -c staff.htdigest 'Protected Area' admin  

If you are using [basic or digest authentication](https://github.com/stefanocasazza/ULib/wiki/Authentication) one can retrieve the logged in user using UHTTP::getUserAuthentication() and augment a users credentials using the functions below:

    UHTTP::getPasswdDB
    UHTTP::setPasswdUser
    UHTTP::revokePasswdUser
    UHTTP::savePasswdDB

