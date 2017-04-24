To get an instance of PrivateKey object, pass in the PEM encoded string
to the `fromPEM` method:

```scala
import co.verdigris.ssl._

// Actual string would be much longer. Abbreviated for example. Also,
// it is extremely bad security practice to embed unprotected PKCS1
// encoded private key into your source code. Never do this for
// production code!!!
val pem =
    s"""-----BEGIN RSA PRIVATE KEY-----
       |MIIJKAIBAAKCAgEAzcpAXdLceRbWR+NApZl+kKNc3xvG5hlnNEFZnyR4DG8Td/cy
       |...
       |-----END RSA PRIVATE KEY-----""".stripMargin

val privateKey = PrivateKeyFactory.fromPEM(pem)
```