# Engage Security
Security in Engage is a broad category covering a variety of areas and use-cases:

## Encryption
### Symmetric Encryption
All symmetric encryption in Engage is performed using the [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) (Advanced Encryption Standard) algorithm with 256-bit keys operating in [CBC](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation#Cipher_Block_Chaining_(CBC)) (Cipher Block Chaining) mode.

### Asymmetric Encryption
Asymmetric encryption is used in Engage during the [TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) encryption setup phase between a client application and a Rallypoint.  The algorithm used in this phase uses a cipher that the Rallypoint and client agree upon based on the X.509 certificates they present to each during the handshake.

### Symmetric Key Derivation
Encryption keys are never stored or transmitted by Engage.  Rather, keys are algorithmically *derived* using the NIST-approved [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2) algorithm.  Here, Engage takes the incoming passphrase/password/PIN (we refer to this as "***Baseline Key Material***" or simply "***BKM***") provided by the user application, combines it with a 128-bit salt, and performs 15,000 iterations of the algorithm (NIST recommends 10,000 iterations) to arrive at the derived, 256-bit, key.

>#### Baseline Key Material is binary!
>Engage is not limited to only printable characters for baseline key material.  Rather, the software supports the full 256-bit range of binary data for BKM.  For example, many/most encryption systems utilize passwords, passphrases, or PIN codes.  This generally means that they need to be human-readable in some form and, therefore, printable.  As Engage is not interacting directly with humans in this regard, the application using the Engage Engine can use any method appropriate to its use-case to obtain BKM from a user or from non-human entities such as provisioning systems. 

### Baseline Key Material Transport
Transportation of BKM is the domain of the application using the Engage Engine.  For example: implementations where human-processable data such as passwords, passphrases, and numbers are concerned; that information can be conveyed through out-of-band means such as one-on-one interactions between team members, secured emails, and a variety of other methods.  Some implementations could choose to use more exotic transport methods such as encrypted QR codes where the QR code is itself protected by a password known only to those using the QR code.

## X.509 Certificates
Engage uses X.509 certificates extensively for purpsoes of encryption, authentication, verification, and data creation.  At minimum, an Engage Engine has a default certificate that it uses for all these purposes but it is possible to use individual certificates for specialized purposes.  For example, connections to different Rallypoints (say within an external to an enterprise) can use different certificates.

### Engage Certificate Storage
When configuration (in the form of JSON) is provided by an application to the Engage Engine, the various certificates to be used may be passed directly in the certificate as [PEM](https://en.wikipedia.org/wiki/Privacy-Enhanced_Mail)-encoded text.  This certificate data often, however, includes the private key with the certificate.  Applications or the platforms they execute on may not always meet stringent data proection guidelines.  To deal with this, Engage offers a set of certificate management APIs that secure certificates and private keys in an encrypted storage container known as a ***certificate store***.  This certificate store is typically physically implemented as an operating system file which may, in turn, be stored securely by the underlying operating system.  That OS-provided secure storage notwithstanding, Engage encrypts this file following a sophisticated security algorithm where the encryption key (AES256-CBC) for the file is comprised of 3 components: an application-provided (binary) password/passphrase/PIN, a 512-bit algorithmically-generated salt contained within the Engage Engine, and a 128-bit initialization vector embedded into the certificate store itself.  (Also, the initialization vector changes every time the file is modified by Engage which, effectively creating a dynamic keying material baseline upon every store modification operation.)

To protect against certificate store hacking, Engage embeds a SHA-256 digest in the certificate store and also validates each element in the store every time that store is opened.  Therefore, for an adversary to obtain access to the content of the store - or to modify it in any way, they would have to know the application-defined passphrase, the algorithmically-generated Engage-provided salt, the IV inside the certificate store, and (finally) understand the method in which the encryption key is generated.

Each certificate (and its private key if applicable), is de-referenced with an application-provided identifier which is then used within the JSON configuration to "point" to the certificate.  For example, JSON containing the actual PEM certificate could be represented as:
```javascript\
.
.
   "security":{
      "certificate":"-----BEGIN CERTIFICATE-----\nMIICLDCCAdKgAwIBAgIBADAKBggqhkjOPQQDAjB9MQswCQYDVQQGEwJCRTEPMA0G\n .... ",
      "certificateKey":"-----BEGIN EC PARAMETERS-----\nBgUrgQQAIw==\n-----END EC PARAMETERS-----\n-----BEGIN EC PRIVATE KEY-----\nMIHbAgEBBEGXac ... "
   }
.
.
```

Or, a certificate store can be used that contains a certificate (and private key) identified with an application-defined value such as "**PrimaryX509**".  In this case, the JSON would look as follows:
```javascript\
.
.
   "security":{
      "certificate":"@certstore://PrimaryX509",
      "certificateKey":"@certstore://PrimaryX509"
   }
.
.
```
In this case, Engage will extract the certicate and key for "**PrimaryX509**" from the active certificate store and insert it directly into its internal configuration without the certificate or key ever being exposed - even to the application itself.

#### Certificate Store Loading & Distribution
Depending on the use-case of the application using the Engage Engine, implementors can choose to implement importing of certificates from with the application.  Or, they may choose to use the "***ecstool***" command-line utility which uses the Engage Engine to manage certificate store files.  Those files may then, in turn, be distributed to end-user devices, servers, and the like using the customer's preferred distribution mechanism such as an MDM, ActiveDirectory, LDAP, dedicated servers, clouds, file copying, shared drive access, etc.  Even public means of distribution - such as email, social media, and public drives - may be used because, ultimately the certificate store has self-contained security accessible only to Engage Engines and then only those Engines where tyhe above-mentioned constraints are satisfied.

