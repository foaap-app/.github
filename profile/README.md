FOAAP, Lda builds the EU Digital Identity Wallet stack in Porto, Portugal: the issuer, the
verifier, and the wallet.

The deadline was 24 December 2026. Every Member State had to be able to offer a wallet, and
every organisation putting credentials into one has to speak OpenID4VCI and OpenID4VP, prove
which wallet it is talking to, and keep each credential revocable for its whole life. Most
open-source issuers are reference implementations whose own authors say they are not for
production.

[cunho](https://github.com/foaap-app/cunho) is the production one. 416 requirements from EU law, the Architecture and Reference
Framework and HAIP, each traced to its source and to the test that proves it. 4,412 tests.
All five OpenID Foundation conformance plans pass. A line-by-line security review in November,
every high finding fixed. It was attacked again in December: four gaps found and fixed, then three
further rounds that found none. Lissi and Paradym store its credentials in their released apps;
the EU reference OpenID4VCI library receives both the PID and the course certificate, in both
formats.

It is open source under AGPL-3.0 and licensed
commercially by FOAAP. FOAAP Wallet is our iPhone wallet: keys generated inside the Secure
Enclave and never leaving it, credentials encrypted on the device. Running on iPhone today,
App Store next.

If you are a QTSP, a public body or a relying party, write to us. The commercial licence
includes support, security updates and help with certification.

---

Issuer: https://demo.foaap.app · Verifier: https://verify.foaap.app

FOAAP, Lda · NIPC 519697014 · Porto, Portugal · paulo@foaap.app
