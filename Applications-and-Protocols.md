## Primitives, Tools and Platforms

### [Semaphore](https://semaphore.pse.dev/)

---

**Capabilities**

a zero-knowledge protocol that allows you to cast a message (for example, a vote or endorsement) as a provable group member without revealing your identity.

### Storage Proofs

---

**Capabilities**

Relatively efficient for making cross-chain claims

**Present Limitations**

The verifier (on-chain or off-chain) must have access to an archive of block header hashes from the source chain.

**Companies & Projects**

Herodotus

### [TLSNotary](https://tlsnotary.org/)

---

```mermaid
mindmap
  root(TLSNotary)  
   data("**SIGNED DATA:**<br />data that is signed by the relevant source of trust")
     (**HTTPS/TLS:** <br/> the server sends responses signed with symmetric key)
   med("**MEDIATED COMPUTATION:**<br />depends on private data from 2 or more sources which must not be revealed")
     (**Notary:** <br/> the notary confirms the TLS signature)
     (**Client:** <br/> the client communicates directly to the server redacts data)
```

**Capabilities**

Generates attestations over arbitrary data obtained over a TLS connection (e.g. API responses) using a designated verifier (the “notary”)

**Present Limitations**

TLS handshake during connection open for only 10 to 20s, so full MPC TLS protocol needs to be able to upload 4-10MB within 10-20s (basically, means it doesn't work nice on bad networks) In fact, MPC stuff in general not going to work for places of poor connectivity.

Need both good bandwidth and good latency — so identifying optimal Notary is point of optimization.

Can only notarize 21kb atm, so small Json responses from APIs works. More bandwidth and lower latency is needed for larger notarization lengths. Techniques in FHE or outsourcing some computation into a trustless coordinator can reduce network overhead and improve UX.

Also more efficient operations in circuit (lower constants), new techniques (IVC) and better hardware will help here as well to allow for generating proofs over larger ciphertexts.

UX issues to solve — need a clean way for users to enter into a TLS notary MPC protocol. Best approach right now is extension, but extensions do come with friction.

The notary can create arbitrary false claims by colluding with itself. Therefore TLS notary is most secure when the verifier is also the notary.

### Web Proofs

---

Prove arbitrary web data sent over TLS.

**Present Limitations**

Implementations require trust assumptions on centralized actors. Approaches either do a 2PC handshake (like TLS Notary), introducing a “designated verifier” trust assumption or they use a proxy, requiring trust in the proxy.

**Companies & Projects**

[Pluto](https://pluto.xyz/)

[Reclaim Protocol](https://www.reclaimprotocol.org/)

[zkPass](https://www.zkpass.org/)

### ZK-coprocessors

---

**Companies & Projects**

- [Axiom](https://www.axiom.xyz/)
- [Brevis](https://docs.brevis.network/)
- [Lagrange ZK Coprocessor](https://www.lagrange.dev/zk-coprocessor)
- 

### [zk-passport-circuits (Rarimo)](https://github.com/rarimo/passport-zk-circuits)

**Capabilities**

Allows for proof of biometric passport data

**Limitations**

Scanning the passport can be difficult, especially for non-technical users, since the location of the biometric chip varies by country and the location of the NFC scanner varies by phone.

### [ZKEmail](https://github.com/zkemail)

---

**Capabilities**

allows for anonymous verification of email signatures while masking specific data

**Limitations**

ZKRegex is a relatively brittle format for e-mails whose layouts and copy are frequently changed

### ZKML

---

**Capabilities**

MNIST sized inference < 1s & 180MB RAM
Decision Trees

**Present Limitations**

State of the Art CNNs from ~10 years ago?

**Companies & Projects**

EZKL

## Concrete Applications

### Airdrops on OP stack

proof of github contribution

### Backpocket

private set intersections on event emails which connect you to other friends who are also going to the event

### [Freedom Tool](https://docs.rarimo.com/ecosystem/freedom-tool/)

Private, anonymous voting with passports in elections

### [Ketl](https://github.com/BigWhaleLabs/ketl-attestation-token) or [Creddd](https://creddd.xyz/)

verified actions for whistleblowing and information sharing

### Postcard

a mobile app for sharing attested images + proof of location

### [Rarime](https://github.com/rarimo/rarime)

Self-custody identity wallet based on zk proofs of passports

### [ZKP2P](https://github.com/zkp2p)

onramp and offramp of crypto using Venmo and other money transfer applications.

### [zkPassport](https://github.com/zk-passport/proof-of-passport)

zk proof of a biometric passport’s government signature enabling users to mint a Soulbound Token.

### [ZKSummit 11 Cursive App](https://github.com/cursive-team/zk-summit)

NFC chips and PSI for networking and contact sharing

### [zuAuth](https://github.com/cedoor/zuauth)

A simple package designed to streamline the development of a zero-knowledge authentication system with Zupass tickets.

### [zuPass](https://github.com/proofcarryingdata/zupass)

keycard where entry is based on ticketing + past behavior

## Theoretical Applications

### Proof of Watermark

Embed hidden watermarks in media and then prove correct “retrieval” using ZKML or other as evidence for legal action.

### Proof of Exploit

Prove you found an exploit without revealing the exploit, useful for payment

### Loyalty Rewards

Members earn rewards through behavior such as purchases.

### RWA Tokenization

Relies on ability to bridge Web2 and Web3 world, for example, using PDFs with Docusign.

### Web3 Vampire Attacks

token to user X if they perform action Z

## Research

### Arke

https://www.youtube.com/watch?v=_TVAYEzDQMM

### ZKCreds

https://eprint.iacr.org/2022/878.pdf

## External Sources regarding Application Space

[47 use cases to save humanity](https://azt3c-st.webflow.io/blog/can-blockchains-and-zero-knowledge-help-humanity-survive-47-real-world-use-cases?utm_source=substack&utm_medium=email)
