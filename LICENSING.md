<p align="center">
  <img src="banner-github-social.png" alt="Omnius — gold hypercube with a blazing red eye" width="100%">
</p>

# Omnius Gather Licensing — plain English

This page summarizes how **Omnius Gather's** code is licensed. It is
scoped to Gather only: other Omnius projects (Persona, Freeport,
Beatstorm, Tephra, SongSense, Maxivisor, Collab, Vessara) keep their
own licensing, currently MIT. This is a plain-English summary, not
legal advice; the actual license texts govern.

Decided by Chris, 2026-12-23.

## The short version

- **Gather backend and official frontend / hosted-site / node / server
  code: AGPL-3.0-only.** Run a modified Gather as a public service and
  the people using it can get the source of the version you run. Forks
  are welcome — "Don't like the rails? Get the fork out" — they just
  can't go closed while serving the public. This exists so a big host
  can't take the community's work, close it, and extract from it.
- **Plugin/theme/API exception:** build on top of Gather through its
  plugin, theme, and API interfaces and your version is yours — closed,
  commercial, under whatever licensing you choose. Small actors building
  through the front door keep what they build.
- **Spec/protocol and SDKs: MIT.** Simple on purpose, so anyone can
  implement the protocol or build against Gather without friction.
- **Contributors keep their own work.** Contributions use a DCO
  (Developer Certificate of Origin) sign-off, not a CLA. You keep your
  copyright. If CereTech likes something you made, we will either make
  our own version or reach out to you for full permission to use yours.
  Friendly provisions that make that easier (for example an optional
  contributor permission grant) are under consideration, not adopted
  terms.
- **Bad actors and platform access:** a derivative platform that acts
  in bad faith may have its platform access — federation, trust
  listings, flagship access — revoked. That is an access policy, not a
  license condition on the code. Anyone may run a node; nobody is
  entitled to the flagship's trust or traffic.
- **Already-released MIT code stays MIT.** License grants already made
  are irrevocable; nothing here takes freedom away from code anyone
  already has. The AGPL policy applies to Gather code going forward.
- **Trademark is separate.** Code licenses grant no rights in the
  Omnius/Gather names or logo. A `TRADEMARK.md` policy is to be drafted;
  until then, don't present a fork as official Gather.

Exact AGPL-3.0 license text and plugin/theme/API exception wording
will ship in the Gather repo with the code, copied from the license
steward and legally reviewed rather than paraphrased.

## Why not MIT for everything?

MIT is a great license — most of Omnius uses it. Gather is the social
layer, and social layers are exactly where a large host can take
community code, improve it privately, run it as a closed harvesting
service, and give nothing back. AGPL-3.0-only for the backend and
official service code closes that one loophole while the
plugin/theme/API exception keeps builders free. Ownership and
portability still rule: your connections and your data are yours,
exportable from day one, whichever node you use.

By CereTech — [github.com/Cere-Tech](https://github.com/Cere-Tech)
