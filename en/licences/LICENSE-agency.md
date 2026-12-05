---
title: Licence Agency
status: public
updated: 2026-12-05
---

# Stonecast — Agency License

**Version 0.5 — revised December 2026 — Effective upon purchase**

This license governs your use of the Stonecast Edition ("the Software") purchased from the official Stonecast store. By purchasing or downloading the Software, you agree to the terms below.

---

## Definitions

An end product is a customized, deployed website operated as a real business.

An Edition is one of the websites of the Stonecast collection, as named in your purchase (for example, Stonecast Basalt). Each Edition is a distinct product. This license covers the Edition you purchased only.

---

## Grant of license

One Agency License grants the right to deploy and operate an unlimited number of production websites using the Software, for multiple end clients.

The license is perpetual and royalty-free. It covers one Edition, including all of its future versions (see Updates).

---

## Permitted use

- Deploy and operate unlimited production websites for multiple clients
- Modify the source code to fit the specific needs of each deployment
- Use the Software for commercial purposes (client projects, internal tools, or resold websites)

---

## White-Label grant

This license includes White-Label rights for all deployments covered by this license. You are authorized to remove or hide the footer credit ("Built with Stonecast") from deployed websites by setting the `STONECAST_LICENSE` environment variable to the domain-locked token issued for that deployment (see Per-deployment tokens).

**This authorization is strictly limited to the legitimate use of the `STONECAST_LICENSE` mechanism provided by Stonecast.** Any modification to the source code of the credit component, any bypass of the license verification mechanism, or any other method of removing or hiding the credit other than the official `STONECAST_LICENSE` variable constitutes a violation of this agreement and triggers automatic and immediate license revocation, regardless of intent.

---

## Per-deployment tokens

Each production deployment covered by this license requires its own domain-locked token. A domain-locked token is issued for a specific domain name and will only activate the White-Label grant on that domain. Presenting the same token on a different domain will not suppress the footer credit.

To obtain a token for a new deployment, contact contact@stonecast.app with the target domain name. Each token is issued individually and may be revoked independently — revocation of one token does not affect other tokens issued under this license.

You are responsible for keeping each token confidential within the scope of the client relationship for which it was issued. Sharing a token outside that relationship, or deploying it on a domain other than the one for which it was issued, constitutes a violation of this agreement.

---

## Updates

This license includes lifetime updates for the Edition purchased, at no additional cost: every future major version (v1, v2, v3 and beyond), intermediate updates, bug fixes, security patches, and framework compatibility updates, delivered as new archive releases.

This license does not include other Editions of the Stonecast collection, services (Launch Setup, coaching, migration), or separate products.

---

## Support

What is guaranteed for life: bug fixes, security patches, framework compatibility, and every major version of your Edition. What is not guaranteed: an individual response time. Stonecast is published by one person. Requests are handled as availability allows, without a response-time commitment. For guaranteed assistance, coaching sessions are available separately.

---

## Anti-redistribution

The Software is licensed solely for the creation of end products. You may not,
whether free of charge or for a fee, directly or indirectly, in whole or in
substantial part, modified or unmodified:

- resell, redistribute, sublicense, lease, lend, or otherwise make the Software
  available as a template, theme, boilerplate, starter kit, scaffold, component
  library, or development tool;
- publish or host the source code (or a substantial part of it) on any public or
  private repository, marketplace, or platform from which a third party could
  obtain it as a starting point for their own projects;
- transfer the Software to any third party except as an integral and inseparable
  part of a delivered end product.

Delivering an end product to a client (where permitted by your license tier) is
not redistribution. Any source code transferred to a client as part of an end
product remains bound to that single deployed website under the license attached
to that deployment, and grants the client no right to redeploy, resell, or
redistribute the Software as such.

---

## Anti-AI-training

You may not use the source code, documentation, or any part of this software as training data for machine learning models, large language models, or any artificial intelligence system, whether for commercial or non-commercial purposes.

---

## Revocation

Stonecast reserves the right to revoke this license immediately and without notice in the event of:

- Any violation of the Anti-redistribution clause
- Any modification to, bypass of, or circumvention of the credit component or the `STONECAST_LICENSE` verification mechanism (see White-Label grant above)
- Any other material breach of this agreement

Upon revocation, you must immediately cease all use and distribution of the Software across all deployments covered by this license.

---

## Warranty

THIS SOFTWARE IS PROVIDED "AS IS," WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NON-INFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES, OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT, OR OTHERWISE, ARISING FROM, OUT OF, OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

## Governing law

This agreement is governed by the laws of France. Any dispute arising from or relating to this agreement shall be subject to the exclusive jurisdiction of the courts of Clermont-Ferrand, France.

---

## Contact

For license inquiries: contact@stonecast.app
