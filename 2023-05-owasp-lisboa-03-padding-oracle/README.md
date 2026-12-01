# One-Time Quantum-Resistant Fully-Homomorphic Padding Oracle

*Cryptography trends, buzzwords, and snake oil for 2023*

- **Event**: OWASP Lisboa #03
- **Date**: 2023-05-30
- **Format**: Talk
- **Slides**: [slides.pdf](./slides.pdf) <!-- Optionally add interactive link: · [Interactive (Google Slides)](https://docs.google.com/presentation/d/ID/present) -->
- **Video**: [Watch on YouTube](https://www.youtube.com/watch?v=Nv2ILzcFKiw)

[![Watch One-Time Quantum-Resistant Fully-Homomorphic Padding Oracle on YouTube](https://img.youtube.com/vi/Nv2ILzcFKiw/mqdefault.jpg)](https://www.youtube.com/watch?v=Nv2ILzcFKiw)

## Abstract

In our modern times, cryptography is all around us, even if we don't notice it. We use it when checking our bank statements, buying pig plushies online, or sending stickers to each other on instant messengers. Given its ubiquity, it is, for the most part, taken for granted by developers: import HTTP/crypto/TLS, throw in a certificate from Let's Encrypt, and don't think much about it while relying on (hopefully) safe defaults.

While sticking with well-vetted libraries should work out of the box for most cases, in certain areas, you need to be a bit more knowledgeable, if only to make good decisions about what libraries to use and how to wrangle all the moving parts into a cohesive and secure system.

Cryptography tends to be full of obscure notation that isn't that dissimilar to magic spells, and "Don't Roll Your Own Crypto" is an often repeated mantra (many times because of the previous statement). Search results for "crypto" have been getting progressively more complicated to navigate, with BTC, XRP, and others taking up all the prime SEO result space.

This talk targets a beginner to an intermediate audience and, starting from a brief overview of core tenets (Kerckhoffs's principle, Schneier's Law, the economy of mechanism, theoretical vs. practical security), will expand upon the current challenges and trends in modern cryptography, from FHE to PQC (including explaining what those are), and also highlight common design pitfalls (and their consequences) and how to reduce your snake oil intake.

## Resources & References

- [OWASP Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- [Police CyberAlarm Uses Alarming Cryptography (Scott Arciszewski)](https://scottarc.blog/2022/07/04/police-cyberalarm-uses-alarming-cryptography/)
- Real-world vulnerabilities discussed: `CVE-2022-26320` (Fermat factorization in Rambus SafeZone), `CVE-2022-0778` (OpenSSL `BN_mod_sqrt()` infinite loop), `CVE-2022-23540` (`jsonwebtoken` algorithm defaults), and the Multichain fastMPC threshold signature extraction flaw.
