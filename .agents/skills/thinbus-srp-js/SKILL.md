---
name: thinbus-srp-js
description: >
  Guidance for adding Secure Remote Password (SRP-6a) authentication
  using Thinbus: browser JavaScript SRP-6a client sessions paired with
  compatible Java server sessions on the Nimbus SRP6a library.
  Key words: SRP, SRP-6a, zero-knowledge password proof, password
  authentication, Secure Remote Password, Nimbus SRP6a, browser
  security, verifier, safe password handling
---

# Thinbus SRP JavaScript: Zero-Knowledge Password Authentication

Thinbus provides a JavaScript [SRP-6a](https://srp.stanford.edu/doc.html#papers) implementation for web browsers to perform a zero-knowledge proof-of-password to a web server. It ships with compatible Java server classes built on the [Nimbus SRP6a Java](https://bitbucket.org/connect2id/nimbus-srp) library.

## Security Note (1.6.3)

Version 1.6.3 ships a security fix in the JavaScript server session: the server now rejects a zero public ephemeral value `A` with `A mod N == 0` at step 2 of the protocol. This closes a malicious-client edge case in the SRP-6a step-2 validation. If you operate a Node.js or JavaScript server session using `SRP6JavascriptServerSessionSHA256`, upgrade to 1.6.3 or later.

## Coordinates

Published to [Maven Central](https://central.sonatype.com/artifact/org.bitbucket.simon_massey/thinbus-srp6a-js/versions): `org.bitbucket.simon_massey:thinbus-srp6a-js:1.6.3`

Maven:

```xml
<dependency>
    <groupId>org.bitbucket.simon_massey</groupId>
    <artifactId>thinbus-srp6a-js</artifactId>
    <version>1.6.3</version>
</dependency>
```

Gradle (Groovy DSL): `implementation 'org.bitbucket.simon_massey:thinbus-srp6a-js:1.6.3'`

Gradle (Kotlin DSL): `implementation("org.bitbucket.simon_massey:thinbus-srp6a-js:1.6.3")`

sbt: `libraryDependencies += "org.bitbucket.simon_massey" % "thinbus-srp6a-js" % "1.6.3"`

## Usage Sketch

The browser client generates the verifier at registration, then runs the login protocol against a Java server session:

```javascript
// Registration (browser): generate salt + verifier, post email, salt, verifier
var client = new SRP6JavascriptClientSessionSHA256();
var salt = random16byteHex.random();
var verifier = client.getVerifierHashedHex(userId, salt, password);

// Login step 1 (browser): given salt and one-time server challenge B
client.step1(userId, password);
var credentials = client.step2(salt, B); // returns A and M1
// Post credentials.A and credentials.M1 to the server
```

```java
// Java server (Nimbus-based), matching SHA-256 parameters
SRP6JavascriptServerSessionSHA256 server = new SRP6JavascriptServerSessionSHA256();
BigInteger B = server.step1(salt, verifier);
BigInteger A = new BigInteger(1, hexToBytes(clientA));
BigInteger M1 = server.step2(A); // validates A mod N != 0, computes M1
// Compare M1 with the posted proof; expire the stored private b afterwards
```

Key points: never transmit the raw password; destroy the client session and the password field after each attempt; store the server's private ephemeral `b` server-side for the short duration of the login and expire it.

## AI Badge

This skill is referenced from the README badge at `.agents/skills/thinbus-srp-js/SKILL.md`.
