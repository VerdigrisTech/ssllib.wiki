To get an instance of X509Certificate object, pass in the PEM encoded
string to the `fromPEM` method:

```scala
import co.verdigris.ssl._

// Actual string would be much longer. Abbreviated for example.
val pem =
    s"""-----BEGIN CERTIFICATE-----
       |MIIGIzCCBAugAwIBAgIJAJW7Ipl+TXmYMA0GCSqGSIb3DQEBCwUAMIGnMQswCQYD
       |...
       |-----END CERTIFICATE-----""".stripMargin

val cert = X509CertificateFactory.fromPEM(pem)
```