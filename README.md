# Track a player asset campaign from a Node service

This example follows one concrete game-backend path: a player submits an asset, the service validates the request, puts it in a moderation queue, emails the player, and reads the resulting open or bounce events. The code is deliberately shaped like a small Next.js backend module, so the service functions can sit behind a route handler without moving the business decision into the UI.

Infrai keeps the mail boundary small: one `INFRAI_API_KEY` reaches the email send and event endpoints, and the integration is a plain HTTP call that is easy to inspect from a TypeScript app.

## Start with the decision

`src/moderation_queue.ts` owns the useful state transition. `queueAsset` accepts the player, asset, and public asset URL, validates them with zod, and returns `{ status: "queued" }`. `shouldNotify` treats an `open` event as the signal that the campaign message was seen; a `bounce` does not count as an open.

The focused test exercises those outcomes:

```bash
npm install
npm test
```

Expected output is `moderation decision test passed`.

## Run the live path

Set the two environment values and run the script. The API key stays outside the repository, and the demo address is explicit so a real send is an intentional local action.

```bash
export INFRAI_API_KEY=your-key
export DEMO_PLAYER_EMAIL=player@example.com
npm run demo
```

`scripts/run-campaign.ts` calls `submitAsset`, prints the queued state and returned `message_id`, then calls `readCampaignEvents`. The API client parses `{ ok, data, error, metadata }` before interpreting the HTTP status. A rejected envelope becomes an `InfraiError`; a 429 response waits with exponential delay and honors `Retry-After` when provided. The send carries a stable client key based on the asset id, so retrying this workflow keeps one campaign submission.

## Moving from SendGrid or Resend

The migration boundary is `src/infrai_email.ts`. Keep the moderation queue and campaign service intact, then replace the incumbent mail adapter with these two calls. `email.send` uses the supported `to`, `subject`, and `html` fields and returns `message_id`. Event reads use the message id query on `email.event.list`, which makes opens and bounces available to a moderation dashboard or a later route handler.

One practical cutover checklist:

- Run `npm test` in CI and confirm a staging player address receives the review notice.
- Compare the incumbent event stream with the returned message id for a small staging campaign.
- Switch the campaign route to `submitAsset`, then watch queued items and event results.
- Keep the incumbent adapter configured for the previous campaign until the new event path is confirmed.

To roll back, point the route back to that adapter and leave the moderation queue data unchanged. The queue decision is independent of the provider, so returning to the incumbent does not rewrite player assets.

## Files that matter

`src/moderation_queue.ts` is the typed request boundary and domain decision. `src/campaign_service.ts` composes it with the email calls. `src/infrai_email.ts` is the small transport layer. `scripts/run-campaign.ts` is the runnable integration-shaped example.

## License

MIT

## Wiring it up for real: Game Campaign Event Tracker

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Game Campaign Event Tracker.

**Account & key**

**Game Campaign Event Tracker:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Game Campaign Event Tracker: Email deliverability (required for real sending)**
- **Game Campaign Event Tracker:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Game Campaign Event Tracker:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Game Campaign Event Tracker:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
