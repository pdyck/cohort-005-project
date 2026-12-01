# In-app notification vendors for Cadence

Research for the wayfinder ticket "Compare in-app notification vendors" (map: "Wayfinder: In-app Notifications PRD").
Question: which third-party vendor should own Cadence's in-app **Notifications** (see `GLOSSARY.md`), and how do Knock, Novu, Courier, MagicBell and SuprSend compare?

Sources are the vendors' own docs, pricing pages and SDK source, read in May 2026. Pricing and feature lists change often, so check them again before signing anything.

## TL;DR

**Recommendation: Knock.** It covers every requirement on the map with first-party pieces: a prebuilt React feed plus headless hooks, a managed WebSocket for live updates, a server-signed per-user JWT that maps cleanly onto Cadence's cookie session and dev user-switcher, vendor-owned seen/read/archived state, preferences, batching, and environments with a sandbox mode for tests. Email and push are extra channels on the same workflows, so adding them later doesn't mean re-platforming.

**Closest alternative: Novu.** It covers nearly the same ground (Inbox component, headless hooks, real-time, HMAC subscriber auth, digests, preferences, dev/prod environments), has **EU data residency on every plan**, an open-source core, and a much cheaper entry tier. Choose Novu over Knock if EU residency or cost matters more than Knock's maturity.

**Courier** is a strong third option, especially if per-send pricing that doesn't grow with each added channel matters. **MagicBell** and **SuprSend** are workable but weaker fits. See the [decision triggers](#trade-offs-that-would-change-the-recommendation).

## What Cadence needs (from the map)

- In-app only for now. Email, push or SMS must be possible later without re-platforming.
- **Live**: Notifications appear without a page reload.
- Every role (Student, Instructor, Team Admin, Platform Admin) can receive them.
- Let the vendor own as much as it can: storage, read state, inbox UI, real-time, preferences.
- The app is React Router in framework mode with SSR. `package.json` pins `react-router` / `@react-router/*` **8.3.0**, not 7. The ticket says v7. Nothing below depends on the difference.
- Identity is a cookie session holding a numeric `userId` (`app/lib/session.ts`, `createCookieSessionStorage`). The dev user-switcher (`app/routes/api.switch-user.ts`) just rewrites `userId` in the session and redirects.

## Comparison at a glance

| | Knock | Novu | Courier | MagicBell | SuprSend |
|---|---|---|---|---|---|
| Prebuilt React UI | Feed popover / feed components [K1] | `<Inbox />`, composable (Bell, Notifications, Preferences) [N1] | `<CourierInbox />`, toasts, preferences [C1][C3] | `FloatingInbox`, `Inbox` [M1] | Drop-in inbox + toasts [S1] |
| Headless | `useNotifications` / `useNotificationStore` hooks [K2] | `useNotifications`, `useCounts`, `useNovu` [N2] | `useCourier()` hook, custom renderers [C3][C4] | Per-component render overrides [M1] (no full headless hook documented) | Headless hooks [S1] |
| Live delivery | Managed WebSocket, handled by the SDK [K3][K4] | Real-time over socket (`socketUrl`) [N2][N3] | Real-time connection after sign-in [C2] | Described as real-time [M5] (mechanism not documented) | Real-time updates [S2] |
| Client auth | RS256 JWT signed by your backend (`signUserToken`), "enhanced security mode" [K5] | HMAC-SHA256 of `subscriberId` with secret key [N3] | Backend calls `POST /auth/issue-token` for a scoped JWT [C5] | HS256 JWT signed with project secret [M2] | ES256 JWT signed with workspace signing key [S3] |
| State owned | seen / read / interacted / archived [K6] | read / seen / archived / snoozed [N1][N2] | read / opened / archived, synced across devices [C2] | read / seen / archived [M3] | read / seen / archived [S2] |
| Preferences | Yes, PreferenceSet per user [K7] | Yes, built into Inbox [N1] | Yes, preference center [C1] | Yes (user primitive) [M4] | Yes, Business plan+ [S4] |
| Batch / digest | Batch function [K8] | Digest step [N4] | Batch node in Journeys / digests [C6] | Not verified | Batch + Digest nodes, Business plan+ [S4] |
| Email/push later | Same workflow, add channel steps [K9] | Same workflow, add channel steps [N5] | Same template routes to more channels; counts as **one** send [C7] | Multi-channel deliveries [M6] | Multi-channel [S5] |
| Environments / test | Dev + prod (+ custom), sandbox mode, test runner [K10][K11] | Dev + prod (+ custom) [N5] | Test + Production, draft keys [C8] | Separate projects per environment [M7] | Sandbox, Staging (Test Mode), Production [S6] |
| Data region | **US only**, EU "by end of 2026" [K12] | **US + EU on all plans** [N6] | EU (Ireland) on Business+ [C7] | Not documented | Multi-region on Enterprise [S4] |
| Entry paid tier | Starter $250/mo incl. 50k messages [K13] | Pro from $30/mo; Team from $250/mo [N6] | $0.005 per send (50k = $250) [C7] | Startup $249/mo incl. 50k deliveries [M6] | Essentials $100/mo (annual), Business $250/mo [S4] |

## Vendor details

### Knock

- **UI.** `@knocklabs/react` ships a real-time feed you can drop in (`KnockProvider` → `KnockFeedProvider` → `NotificationIconButton` + `NotificationFeedPopover`) [K1]. For custom UI, the headless hooks `useNotifications` and `useNotificationStore` return `items` and `metadata` (`unread_count`, `unseen_count`). In headless mode you call `markAllAsSeen()` yourself [K2]. Styling can be overridden [K1].
- **Live.** "Knock provides a real-time web socket connection for your users to subscribe to new messages" [K3]. The SDK manages connect, reconnect and delivery. Your CSP must allow Knock's WebSocket hosts [K4].
- **Auth.** Public API key on the client and secret key on the server. In production, turn on **enhanced security mode**: the backend signs an **RS256 JWT** with `sub` = user id (plus `iat` and `exp`, default expiry 3600 s) using `signUserToken` from `@knocklabs/node`, then passes it as `userToken` to `KnockProvider` [K5]. Tokens can be limited with `grants` such as `user/feed_read` and `user/feed_write` [K5]. `KnockProvider` accepts `onUserTokenExpiring` / `timeBeforeExpirationInMs` for refresh [K14]. With enhanced security off (the default), anyone who knows a user id can read that feed [K1][K5], so production must turn it on.
- **State and storage.** Engagement statuses `seen`, `read`, `interacted` and `archived` are stored as timestamps [K6]. Archived items are hidden from the feed by default [K3]. The badge counts `unseen` by default [K15]. Message content can't change after it's generated: "If a message becomes out of date, archive it and trigger the workflow again" [K15]. This matters for "Notifications about things that have since changed". **Retention:** message *logs* are kept 30 days (90 on Enterprise), but "in-app feed notifications are available indefinitely" [K16].
- **Vendor-owned features.** Workflows and templates (version-controlled with commits) [K10], batching by recipient and an optional batch key, windows up to 90 days [K8], preferences by category, channel type, channel or workflow, with environment and tenant defaults [K7].
- **Later channels.** Workflows send to email, SMS, push and chat from the same API call [K9].
- **Environments and tests.** Accounts start with production. Enabling environments adds development, where you build and then promote content [K10]. Users and data are isolated per environment [K10][K17]. The test runner and the API (`settings.sandbox_mode`) can force **sandbox mode**, which generates messages without delivering them to providers [K11].
- **Data and PII.** A user needs only a stable `id`. Knock recommends a primary key, not an email. `email`, `name` and `phone_number` are optional and only needed by channels that use them [K17]. Customer-data obfuscation in the dashboard and filtered log keys are available [K18]. SOC 2 Type 2, GDPR, CCPA and HIPAA. **EU data residency is not available yet, expected by end of 2026** [K12].
- **Pricing.** Free tier up to 10,000 messages/month. Starter **$250/month including 50,000 messages, then $0.005 each**. A "message" is one message to one user on one channel [K13].

### Novu

- **UI.** `<Inbox />` from `@novu/react` is "prebuilt, ready-to-use, and fully customizable". It is built from sub-components (Bell, Notifications, InboxContent, Preferences), with tabs, snooze, localization and preferences built in [N1]. It supports custom notification rendering and click routing (`routerPush`) [N7].
- **Headless.** `useNotifications` (pagination, real-time), `useCounts` (unread/unseen counts kept up to date in real time) and `useNovu` for actions like read and archive [N2].
- **Live.** Real-time out of the box. EU accounts set `socketUrl` to `wss://eu.socket.novu.co` [N3][N8].
- **Auth.** Enable HMAC on the In-App integration, then compute `HMAC-SHA256(secretKey, subscriberId)` on the server and pass it as `subscriberHash` [N3]. Updating a subscriber profile from the client also requires HMAC [N8].
- **Vendor-owned features.** Workflows (versioned, per environment) with channel steps and Delay/Digest action steps [N5][N4], subscriber preferences [N1], contexts for multi-tenancy [N9].
- **Environments and tests.** Organizations have Development, Production and custom environments, each with its own subscribers, keys and integrations [N5]. A "Keyless" mode exists only for trying out the UI (data expires in 24 h) [N8]. I found no documented per-trigger sandbox flag like Knock's.
- **Data and PII.** A subscriber needs only `subscriberId`. Profile fields (`firstName`, `email`, …) are optional [N8]. **US and EU data residency on all plans, including Free** [N6]. The core is open source and self-hosting is an Enterprise option [N6][N10].
- **Pricing.** Billed per *workflow run*. Free 10,000 runs/month. **Pro from $30/month (30k+ runs)**. Team from $250/month (250k+ runs, up to 10 environments). The Free tier caps you at 5 workflows and 2 environments [N6].
- **Not verified:** how long Novu keeps Inbox notifications.

### Courier

- **UI.** `@trycourier/courier-react` (v8+) provides `<CourierInbox />`, toasts and a preference center. All three share one `signIn` and sync in real time [C1][C3]. You can replace parts of the UI or build your own on `useCourier()` (feeds, `totalUnreadCount`, actions) [C3][C4]. A custom UI must call `inbox.listenForUpdates()` itself, or it won't update live [C3].
- **Live.** "New messages appear live. Read, opened, and archived states sync across every device" [C2].
- **Auth.** The backend calls `POST /auth/issue-token` with the API key and a scope such as `user_id:<id> inbox:read:messages inbox:write:events`, plus an `expires_in`, and the client calls `signIn({ userId, jwt })` [C5]. Courier warns to read the user id from your own session, never from the request [C5]. That is exactly how Cadence's session works.
- **Retention.** Inbox messages are kept **1 year**, including archived ones. A per-message `expiry` can drop them sooner [C2].
- **Later channels.** One template can route to email, SMS, push, chat and inbox. **A multi-channel template counts as one send** [C7].
- **Environments and tests.** Test and Production are separate, with their own keys, templates and logs. Draft keys (`dk_`) preview unpublished templates [C8]. **Sends from Test count toward billing** [C7].
- **Data.** EU datacenter (Ireland, `api.eu.courier.com`) on Business and Enterprise [C7].
- **Pricing.** Developer plan free for 10,000 sends/month. Business **$0.005 per send, counting from the first one** (50k = $250, 200k = $1,000) [C7].

### MagicBell

- **UI.** `@magicbell/react` provides `Provider` (takes a user JWT), `FloatingInbox` and `Inbox`, with read/unread states and custom item rendering [M1].
- **Auth.** User JWT signed **HS256** with the project secret key. The payload has `user_external_id` (or `user_email`) and `api_key`. The docs example sets `expiresIn: '1y'` [M2]. MagicBell prefers external IDs over emails [M4].
- **State.** Notifications track read, seen and archived [M3].
- **Environments.** Make a separate project per environment ("Create projects for staging/production environments") [M7].
- **Pricing.** Builder free (1,000 deliveries/month). **Startup $249/month (50,000 deliveries, $0.0025 each after)**. Deliveries are counted per channel [M6].
- **Gaps:** I found no current first-party docs on digest/batching, data region, or a full headless hook. The docs site is thinner than the others.

### SuprSend

- **UI.** `@suprsend/react` offers a drop-in inbox or headless hooks. Toasts and avatars are included, and read/seen/archived state is stored for you [S1][S2].
- **Auth.** **ES256 JWT** signed with a workspace signing key. The payload has `entity_type: "subscriber"`, `entity_id: <distinct_id>`, `exp`, and optionally `scope.tenant_id` [S3]. It replaced the older HMAC scheme [S1].
- **Environments.** Sandbox, Staging and Production workspaces by default, fully isolated. Staging has **Test Mode**, which delivers only to designated internal testers [S6].
- **Pricing.** Free 10k notifications/month. Essentials $100/month billed annually (50k). **Batching, digest and user preferences need the Business plan, $250/month** (50k, then $5 per 1,000). Multi-region and self-hosting are Enterprise [S4].

### Other options considered

None of the vendors' own docs pointed to a clearly stronger option outside the shortlist. A DIY build (SSE plus Cadence's own tables) goes against the map's "use as much of the vendor as possible" note, so I didn't evaluate it.

## Fit with Cadence specifically

**Identity and the dev user-switcher.** Every vendor uses the same pattern: the server signs or issues a per-user credential, and the client SDK presents it. For Cadence:

1. The root loader reads `userId` from the session (`getCurrentUserId`) and returns `{ vendorUserId, userToken }`. The token is signed server-side: Knock `signUserToken` [K5], Novu HMAC [N3], Courier issue-token [C5].
2. The client provider gets `user.id` and `userToken` from loader data.
3. The dev user-switcher sets a new `userId` and redirects, so the loader runs again and returns a new id and token. The provider has to re-authenticate. Keying the provider on the user id (`key={vendorUserId}`) is the simplest way to force a clean socket for the new user. This needs checking in a spike, but nothing in any vendor's auth model stops it.
4. Vendor user ids should be namespaced, for example `user_<id>`, so dev, test and seed data never collide. Knock suggests prefixing ids by type [K17]. Each vendor environment also has its own isolated users [K10][N5][S6].

**SSR.** All five SDKs are client-side: socket, browser storage, custom elements. Knock's and Courier's Next.js guides render the feed in a client component [K19][C3]. In React Router framework mode, render the bell/feed only after hydration (a client-only wrapper or `useEffect` mount), and keep the server SDK (`@knocklabs/node`, `@novu/api`, `@trycourier/courier`) in `.server.ts` modules.

**Avoiding real Notifications in tests.** The safest pattern is the same for every vendor: put triggering behind a small `notifier` module in Cadence and swap in an in-memory fake in Vitest, so unit tests never call the network. For manual or local runs, point at the vendor's dev environment. Knock can also force `settings.sandbox_mode` per trigger [K11]. Courier bills Test sends [C7], which is another reason to fake in tests.

**Minimum PII.** Only a stable opaque id is needed for in-app. No email or name is required until the email channel is added [K17][N8][M4]. The Notification content itself (course titles, a Refund Request's status) does go to the vendor, so the PRD should keep payloads to ids plus display text, without reasons or amounts unless needed. Knock's filtered log keys can keep chosen payload keys out of its logs [K18].

## Rough cost at Cadence scale

Illustrative only, since the map says pricing doesn't decide. Assume ~50,000 in-app Notifications/month:

| Vendor | Approx. monthly | Basis |
|---|---|---|
| Knock | $250 | Starter includes 50k messages [K13] |
| Novu | ~$30–$250 | Pro from $30 for 30k+ runs; Team $250 for 250k+ [N6] |
| Courier | $250 | 50k × $0.005 [C7] |
| MagicBell | $249 | Startup includes 50k deliveries [M6] |
| SuprSend | $100–$250 | Essentials $100 (no digest/preferences); Business $250 [S4] |

Under ~10k/month, Knock, Novu, Courier and SuprSend all have free tiers [K13][N6][C7][S4].

## Recommendation

**Knock**, in enhanced security mode, with one development and one production environment:

- Use the prebuilt `NotificationFeedPopover` at first. The headless hooks give a way out if Cadence's design needs it [K1][K2].
- Knock owns storage, seen/read/archived state, live delivery, preferences and batching. Cadence owns *when* to trigger and *what data* to send.
- Adding email or push later means adding channel steps to the same workflows [K9].
- Its docs, SDK source (MIT-licensed JS SDKs [K20]) and testing story (sandbox mode, environments) were the most complete of the five.

## Trade-offs that would change the recommendation

- **EU data residency is required now** → **Novu** (EU on all plans [N6]) or **Courier** (EU on Business [C7]). Knock has no EU region until its stated end-of-2026 target [K12].
- **Cost or self-hosting matters** → **Novu**: $30 entry tier, open-source core, self-hosting on Enterprise [N6].
- **Many channels per Notification later, with flat per-send cost** → **Courier**, where a multi-channel template is one send [C7]. With Knock, each channel's message counts [K13].
- **Long in-app history with explicit expiry** → Courier documents 1-year retention plus per-message expiry [C2]. Knock keeps feed items indefinitely [K16]. Novu's retention isn't verified.
- **Batching or digests needed on a small budget** → avoid SuprSend Essentials, which leaves out digest and preferences [S4].
- **MagicBell** is only worth a look if its UI is strongly preferred. Its public docs leave digest, data region and headless use unanswered.

## Open questions for follow-up tickets

- Spike: does `KnockProvider` (or the chosen SDK) reconnect cleanly when the dev user-switcher changes users? Is a `key` on the provider enough?
- Does sandbox mode apply to the in-app feed channel, or only to out-of-app providers? [K11] doesn't say which.
- How long does Novu keep Inbox notifications, if Novu is chosen?

## Sources

Knock
- [K1] https://docs.knock.app/in-app-ui/react/feed
- [K2] https://docs.knock.app/in-app-ui/react/headless/feed
- [K3] https://docs.knock.app/in-app-ui/api-overview.md
- [K4] https://docs.knock.app/in-app-ui/feeds/socket-behavior.md
- [K5] https://docs.knock.app/in-app-ui/security-and-authentication
- [K6] https://docs.knock.app/send-notifications/message-statuses.md
- [K7] https://docs.knock.app/preferences/overview
- [K8] https://docs.knock.app/designing-workflows/batch-function
- [K9] https://docs.knock.app/send-notifications/delivering-notifications.md (index: https://docs.knock.app/llms.txt)
- [K10] https://docs.knock.app/concepts/environments
- [K11] https://docs.knock.app/send-notifications/testing-workflows.md
- [K12] https://docs.knock.app/developer-tools/security.md
- [K13] https://knock.app/pricing
- [K14] https://github.com/knocklabs/javascript/blob/main/packages/react-core/src/modules/core/context/KnockProvider.tsx
- [K15] https://docs.knock.app/integrations/in-app/feeds.md
- [K16] https://docs.knock.app/manage-your-account/data-retention.md
- [K17] https://docs.knock.app/concepts/users
- [K18] https://docs.knock.app/manage-your-account/data-obfuscation.md
- [K19] https://docs.knock.app/getting-started/quick-start/nextjs.md
- [K20] https://github.com/knocklabs/javascript (license: MIT)

Novu
- [N1] https://docs.novu.co/platform/inbox/overview
- [N2] https://docs.novu.co/platform/inbox/headless-mode.md
- [N3] https://docs.novu.co/platform/inbox/prepare-for-production.md
- [N4] https://docs.novu.co/platform/workflow/add-and-configure-steps/configure-action-steps/digest.md
- [N5] https://docs.novu.co/platform/how-novu-works.md
- [N6] https://novu.co/pricing
- [N7] https://docs.novu.co/_llms/notify.txt (index of Inbox customization pages, incl. notification-click-behavior)
- [N8] https://docs.novu.co/platform/inbox/setup-inbox.md
- [N9] https://docs.novu.co/platform/concepts/tenants.md
- [N10] https://github.com/novuhq/novu

Courier
- [C1] https://www.courier.com/docs/platform/inbox/inbox-overview
- [C2] https://www.courier.com/docs/in-app/how-the-inbox-behaves.md
- [C3] https://www.courier.com/docs/sdk-libraries/courier-react-web.md
- [C4] https://www.courier.com/docs/in-app/build-a-custom-inbox.md
- [C5] https://www.courier.com/docs/in-app/authenticate-users.md
- [C6] https://www.courier.com/docs/guides/batch-notifications-into-a-daily-digest-in-node.md (index: https://www.courier.com/docs/llms.txt)
- [C7] https://www.courier.com/docs/workspaces/billing.md and https://www.courier.com/pricing
- [C8] https://www.courier.com/docs/guides/go-live.md

MagicBell
- [M1] https://www.magicbell.com/docs/libraries/react
- [M2] https://www.magicbell.com/docs/api/authentication/user
- [M3] https://www.magicbell.com/docs/primitive/notification
- [M4] https://www.magicbell.com/docs/primitive/user
- [M5] https://github.com/magicbell/magicbell-js (repo description: "The real-time notification inbox")
- [M6] https://www.magicbell.com/pricing
- [M7] https://www.magicbell.com/docs/quick-start

SuprSend
- [S1] https://docs.suprsend.com/docs/react-inbox-integration.md
- [S2] https://docs.suprsend.com/docs/inbox-overview.md
- [S3] https://docs.suprsend.com/docs/client-authentication.md
- [S4] https://www.suprsend.com/pricing
- [S5] https://docs.suprsend.com/docs/what-is-suprsend.md (index: https://docs.suprsend.com/_llms/documentation.txt)
- [S6] https://docs.suprsend.com/docs/workspaces.md

Cadence code
- `app/lib/session.ts`, `app/routes/api.switch-user.ts`, `package.json`
