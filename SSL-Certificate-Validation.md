Localeapp.com uses https everywhere but certificate validation is turned off by default. This is because ruby doesn't know how to read the certs from the OSX keychain. You can turn verification on and tell the gem where the latest CA certificates are by adding:

    config.ssl_verify = true
    config.ssl_ca_file = /path/to/ca_cert.pm

See [this article on Ruby Inside](http://www.rubyinside.com/how-to-cure-nethttps-risky-default-https-behavior-4010.html) for some more details.