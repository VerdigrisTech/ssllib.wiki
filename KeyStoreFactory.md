To get an instance of KeyStore object, pass in the certificate and
private key:

```scala
import co.verdigris.ssl._

// Actual string would be much longer. Abbreviated for example.
val certPem =
    s"""-----BEGIN CERTIFICATE-----
       |MIIGIzCCBAugAwIBAgIJAJW7Ipl+TXmYMA0GCSqGSIb3DQEBCwUAMIGnMQswCQYD
       |...
       |-----END CERTIFICATE-----""".stripMargin

val privateKeyPem =
    s"""-----BEGIN RSA PRIVATE KEY-----
       |MIIJKAIBAAKCAgEAzcpAXdLceRbWR+NApZl+kKNc3xvG5hlnNEFZnyR4DG8Td/cy
       |...
       |-----END RSA PRIVATE KEY-----""".stripMargin

val cert = X509CertificateFactory.fromPEM(pem)
val privateKey = PrivateKey.fromPEM(pem)
val keyStore = KeyStoreFactory.fromCertAndKey(cert, privateKey, "somekeystorepassword")
```

If you have the PEM encoded string for both certificate and private key,
you can also pass them in directly instead of trying to pass in
X509Certificate and PrivateKey object which requires more boilerplate
code:

```scala
// certPem and privateKeyPem from above example
val keyStore = KeyStoreFactory.fromCertAndKey(certPem, privateKeyPem, "reallysecurepassword1234")
```
