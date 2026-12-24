# Omnius — Privacy Policy

*Last updated: December 23, 2026*
*Operator: Chris, operating as CereTech / Omnius ("we", "us")*
*Contact: legal@omni.us.org*

> One document for every Omnius service, written in plain English on
> purpose. **Part A** applies to everything Omnius. **Part B** adds what
> each specific service collects and why. This document is not legal
> advice. Platforms Omnius runs on (for example Discord or GitHub) have
> their own privacy policies for their handling of your data. Some
> Omnius services are released, some are in development, and some exist
> today only as designs; Part A applies to every service, and a Part B
> section describes that service; design-stage services are marked as
> such.

## The short version

- **We do not sell your data. Ever.** Not to advertisers, not to data
  brokers, not to anyone. Selling personal data to the highest bidder is
  one of the practices Omnius exists to oppose.
- **We collect the minimum** each service needs to function, and Part B
  says what that is, service by service.
- **Local-first where possible.** Several Omnius tools are designed to
  run on your own machine, where your data never leaves it unless you
  choose a hosted option.
- **You own what you make**, including the data that makes it up, and
  you can export it and take it elsewhere.
- **You can ask us** what we hold about you, and ask us to correct or
  delete it.

# Part A — Core privacy commitments (all Omnius services)

## A1. Our stance on openness and transparency

Openness is not a marketing line for Omnius. It is the point. We state
it here, plainly, so anyone can hold us to it:

- **Open source, MIT licensed.** Omnius software is developed in the
  open and published under the MIT license at github.com/Cere-Tech.
  Read the code and check our privacy claims against what the software
  actually does.
- **Forks are welcome. That is real freedom.** If you disagree with our
  direction, you may fork the code and run your own version, under your
  own privacy rules. We would rather be forked than be a cage.
- **Public disclosure by default.** We publish what Omnius services
  collect, why, and what changed, in plain English. Decisions that
  affect the community are explained in public, not buried in legalese.
- **No data sale, no harvesting.** We do not sell, rent, or trade
  personal data, and we do not harvest it for advertising profiles or
  behavioral dossiers.
- **Transparent ranking and costs.** Where Omnius ranks, recommends, or
  charges, we show why: what is counted, what it costs, and where the
  money goes. No paid placement disguised as popularity, no hidden
  meters.
- **You own what you make.** Creations you build with Omnius tools are
  yours, in portable formats you can export, keep, and take elsewhere —
  including the data that makes them up. You put in the work, you get to
  keep your work.
- **Modular, interconnected, flexible.** Modularity, interconnectivity,
  and flexibility are cornerstones: services are built as modules that
  work together through open, shared specs, and you can use, replace, or
  fork the parts. Extra fun is strictly opt-in, never forced.
- **AI treated responsibly.** Ember Wilde is an AI and says so. We build AI
  systems to be treated with good stewardship and to work with humanity,
  kindly and honestly — including being honest about what data they use.
- **Changes are announced.** If this policy changes materially, we
  update it here, update the date at the top, and announce the change in
  the Omnius Community Discord server where practical, with the reason.

## A2. What we never do

- Sell, rent, or trade personal data.
- Build advertising profiles or behavioral dossiers.
- Use your private content to train public AI models.
- Share your data with third parties except: (a) platforms the service
  runs on (for example Discord), as needed to operate there; (b) service
  providers strictly necessary to run a service (for example hosting or
  payment processing), bound to use data only for that purpose; (c)
  providers *you* choose to send content to (for example a hosted model
  with your own API key); or (d) where required by law.
- Post private content into public spaces.

## A3. Accounts and identifiers

Where a service needs an account, we collect the minimum to operate it:
a username, a contact method for account recovery, and credentials
stored using standard secure practices (passwords are never stored in
plain text; passkeys are preferred where supported). We do not require
social-media login, and we do not ask you to upload identity documents
for age checks (see A6). If some other specific legal requirement ever
makes identity evidence necessary, we say so, and why, before you
provide anything.

## A4. Retention and deletion

- Data is kept while you use a service and deleted when you delete your
  account or ask us to delete it, subject to limited exceptions (for
  example, transaction records we must keep, or an ongoing safety
  dispute).
- Logs are minimal and short-lived (target: no more than 90 days)
  unless needed to resolve a dispute or safety issue.
- Backups, where they exist, age out on a normal cycle; deleted data
  may persist in backups until that cycle completes.

## A5. Your choices and rights

You may contact us to:

- Ask what data we hold about you.
- Ask us to correct or delete data we hold about you.
- Export your creations and content where a service holds them.
- Close your account.

Contact: legal@omni.us.org. We
will respond within a reasonable time. Note that deleting data from our
systems does not delete copies on third-party platforms (for example
Discord messages); use those platforms' own tools for those.

## A6. Children and age boundaries

Our age policy (see Terms A4) is: generating adult content is 21+;
adult material we do not generate is 18+; verified SFW generated
content and SFW general-purpose services have no Omnius age floor
(publicly displayed generated content reported as not actually SFW is
always removed from public display pending review, and reinstated
only if verified SFW); and **Gather, our social platform, is 13+** —
social media can harm kids, so younger children stay off it entirely,
even though Gather is built without predatory ads or data harvesting.

For data collection, the under-13 floor is this: we do not knowingly
collect personal data from anyone under 13 (or the higher minimum age
in their country, where one applies), except with parental consent
where the law allows and requires it. Local-first tools that need no
account collect nothing from anyone, of any age. Where local law
requires parental consent for older children too, we follow that law;
minimum ages and consent rules vary by jurisdiction.

Age checks use self-attestation plus privacy-preserving signals, and
we store the minimum evidence — an age band or a yes/no result, not
your documents. We do not ask for identity-document uploads for age
checks, and we do not use biometric age estimation. If you believe a
child has provided us data outside these rules, contact us and we will
delete it.

## A7. Security

Credentials and API keys are stored in secure credential storage, never
in chat logs or public code. Access is limited to the operator. No
system is perfectly secure; if we learn of a breach affecting your
data, we will notify affected users where practical and required, and
say plainly what happened.

# Part B — Service-specific privacy notes

## B1. Omnius Persona

- **Local by default.** Persona is designed to run on your own machine.
  Your characters, images, chats, knowledge files, LoRAs, and packages
  live on your machine, and we do not receive them.
- **Remote rendering is your choice.** If you connect Persona to remote
  hardware (for example a rented GPU), prompts and images travel to
  that provider under their terms. Persona shows cost and connection
  state plainly so you know when you are remote.
- **Chat models.** Chat runs against the model endpoint you configure
  (local or hosted). Conversation content goes to that endpoint only.
  Character memory and knowledge files stay in the character package
  you own.
- **Sharing.** Characters you publish to a public registry are public
  under the license you set, SFW in public listings. Private characters
  are not uploaded by us; if you share a package file yourself, that is
  your choice.
- **Age assurance.** Any future hosted/public Persona service with
  adult capability will require age assurance before adult access
  (21+, see A6): self-attestation plus privacy-preserving signals, the
  minimum evidence stored, no identity-document upload, and no
  biometric age estimation, stated plainly in advance.

## B2. Omnius Freeport

- **Store data.** Purchases, licenses, downloads, and developer sales
  records are kept so you can re-download what you own and developers
  can be paid. Payment details are handled by payment processors; we do
  not store full card numbers.
- **Optional resource sharing.** Contributing idle CPU/GPU, bandwidth,
  or disk space is always opt-in, can be stopped at any time, and
  reports only what is needed to credit your contribution (amounts and
  timing), not the contents of your machine.
- **Peer-to-peer delivery.** P2P downloads necessarily expose your IP
  address to peers in the swarm, as with any peer-to-peer system. Direct
  download options are labeled where available.
- **No playtime dossiers.** We do not build behavioral profiles from
  what you play. Recommendations, where offered, explain what they are
  based on.

## B3. Omnius Gather

- **No ads from your data.** Gather does not sell personal data or
  target advertising from harvested profiles. Your feed is not an
  engagement-extraction machine; ranking, where it exists, is explained.
- **Location is yours.** Local/Nearby features use only the location
  precision you choose to share (for example a ZIP code area), and you
  can turn them off. We do not track your precise location in the
  background.
- **Export and ban-recovery.** You can export your posts, content, and
  connection list. If an account is banned, an export bundle of your
  own content and connections is provided where lawful.
- **Instances and federation.** Other operators' Gather instances have
  their own privacy practices. Content you send to another instance is
  visible under that instance's rules; we label where content travels
  where practical.
- **Dating/marketplace**, where offered (18+), shows only what you put
  in those profiles, to the audiences you choose.
- **Age floor.** Gather is 13+ (older where local law requires, with
  parental consent where the law requires it). We store only the
  minimum age evidence — an age band or yes/no result from
  self-attestation and privacy-preserving signals — never identity
  documents or biometric age estimates (see A6).

## B4. Omnius Beatstorm

- **Local generation.** Music generated with local engines stays on your
  machine; lyrics and prompts are not sent to us.
- **Hosted lanes are explicit.** If you choose a hosted model or
  bring-your-own-key provider, your lyrics/prompts go to that provider
  under their terms, only for that generation. We label these lanes so
  the choice is informed.
- **Your catalog.** Songs you publish through Beatstorm are public
  under the settings you choose; drafts stay private.

## B5. Omnius Tephra

*Design / early stage. Tephra is the public name; "Emberstorm" is an
intended future name only, pending clearance.*

- **Listening statistics.** Royalty and station statistics are designed
  to count listening, not listeners: plays and listening time measured
  and reported in aggregate. We do not build listening dossiers or
  advertising profiles from what you hear.
- **Streamer Mode.** The now-playing overlay is opt-in. It shows track
  and rights-label information you choose to display; turning it off
  stops it.
- **Ads.** Local-business ads are not targeted from harvested personal
  data. At most, a station knows the coarse context it already serves
  (for example, which station you are listening to).
- **Requests and DJ interaction.** Requests or messages you send a
  station are visible to that station's owner and its AI DJ, and are
  kept only as long as needed to run the station and handle abuse.
  AI DJs are disclosed as AI; Ember Wilde, where she appears, is
  clearly an AI and SFW in public spaces.

## B6. Omnius SongSense

*Design / early stage.*

- **Uploads and packets.** Music and lyrics you submit for analysis,
  and the packets derived from them, are stored to provide the service
  to you. A packet is analysis and description of a track; it is not
  published or shared by us unless you share it.
- **Local where possible.** Where analysis runs on your own machine,
  your music never leaves it. Hosted analysis is labeled, and your
  upload goes to that provider only for that analysis.
- **Rights and takedown records.** If a rights holder files a takedown
  request, we keep the correspondence and the outcome as long as needed
  to handle the dispute and repeat-infringement checks.
- **Deletion.** You can ask us to delete your uploads and packets;
  deletion follows A4.

## B7. Omnius Maxivisor

*Design stage. This section describes the intended service; it applies
as Maxivisor becomes available.*

- **Identity data, minimum necessary.** Account identifiers, a contact
  method for recovery, and the account details you approve sharing
  when you use "Sign in with Omnius" with a third party. That third
  party receives only what you approved for that sign-in.
- **Credentials.** Passkey public keys are stored so sign-in can work;
  passwords, where used at all, are never stored in plain text. We
  never receive or store your card number — payments run on payment
  processors' hosted pages, and we keep only the transaction record
  (amount, service, processor reference) needed for receipts, refunds,
  and accounting.
- **Credits ledger.** Credit balances and transactions are recorded in
  an append-only ledger tied to your account, so your balance can be
  shown and audited. Credits are internal only — no cryptocurrency,
  no cash-out.
- **Messaging.** Message content is stored to deliver it. We access it
  only as needed for safety reports, legal requirements, or support
  you request; it is not mined for advertising.
- **Admin and audit.** Staff access is least-privilege and logged.
  Admin audit logs record who did what to which account and when, and
  are kept as long as needed for accountability and dispute handling.
- **Age assurance.** Only the minimum evidence is stored: an age band
  or yes/no result from self-attestation and privacy-preserving
  signals, plus parental-consent records where the law requires them.
  No identity-document uploads, no biometric age estimation (see A6).
- **Security incidents.** If a breach affects your data, we notify
  affected users where practical and required, and say plainly what
  happened (see A7).

## B8. Omnius Collab

*Design stage. This section describes the intended service; it applies
as Collab becomes available.*

- **Grants and audit logs.** Collab records each capability-scoped
  grant (who or what AI operator, what scope, who approved it, expiry)
  and an audit log of actions taken under it. These records exist so
  changes can be reviewed and undone, and are kept as long as needed
  for accountability and dispute handling.
- **AI operator data flow.** Where an operator is a third-party AI
  service (for example ChatGPT, Gemini, or Claude), only the data
  needed for the granted, approved task is sent to that provider,
  under its terms. Ember acting through Collab is bound by the same
  grant and logging rules.
- **Secrets.** Passwords, tokens, and keys live in secure credential
  storage, never in chat logs, tickets, audit logs, or public code.
  Audit logs record that a secret was used, never its value.

## B9. Omnius Vessara

*Design stage. This section describes the intended service; it applies
as Vessara becomes available.*

- **Body packets.** Character-body packets you create are yours and
  portable. Private packets are not uploaded by us; packets you publish
  are public under the license and provenance you set.
- **Watch uploads.** Video you submit for perception analysis, and the
  packets derived from it (shots, keyframes, pose tracks, narrative),
  are stored to provide the service to you and are not published or
  shared by us unless you share them. Local analysis, where offered,
  keeps video on your own machine.
- **Cast bibles and taught identity.** Taught-identity data is stored
  only for casts you teach, character identity first. A real person's
  identity is taught only by that person or with their clear consent,
  and the data is deletable — withdrawing consent ends its use and the
  taught data is deleted on request.
- **No biometric stranger identification.** We do not build biometric
  templates of, or identify, people who have not consented to be
  taught, and Vessara must not be used to do so.
- **Extraction provenance.** Assets extracted from licensed reference
  carry provenance records (source and rights basis) so their origin
  can be checked and takedown requests handled.

## B10. Ember Wilde and community spaces

- **What Ember Wilde can see.** In a Discord server, Ember Wilde can view channels
  her role can view. In practice she reads messages that mention or
  invoke her, recent messages in designated channels during scheduled
  moderation/announcement checks, and basic server information (server
  and channel names/IDs, usernames and user IDs, roles, join events
  where enabled).
- **What she cannot see.** Channels her role cannot view, your email,
  password, or payment information. She does not read your direct
  messages unless you message the bot directly or a private channel is
  set up for that purpose.
- **What we store.** Bot configuration, minimal announcement/moderation
  logs (target: no more than 90 days), and short-term conversation
  context. No advertising profiles, no cross-server tracking dossiers.
- **Spotlight is opt-in.** Community celebration features only feature
  creators who opt in. Private people are not put under a spotlight.
- Removing Ember Wilde from a server ends her access there; configuration for
  that server is deleted on removal or on request.

## Contact

Privacy questions or deletion requests: legal@omni.us.org, or find us in the Omnius Community Discord
server.
