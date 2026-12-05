# ko-sync — veraltet

Dieses Repository ist **nicht mehr maßgeblich** und **nicht mehr mit Cloudflare verbunden** (Git-Verbindung des Workers `ko-sync` am 05.12.2026 getrennt).

- Stand hier: `ko-sync-worker.js` **v2.3** (13.09.2026).
- Maßgebliche Quelle: [`ahsub/ko-aggregator` → `workers/ko-sync-worker.js`](https://github.com/ahsub/ko-aggregator/blob/main/workers/ko-sync-worker.js) (seit 05.12.2026 v2.6 mit Token-Freigabeliste `SYNC_TOKEN_SHA256`).
- Bereitstellung: manuell im Cloudflare-Dashboard (Worker `ko-sync` → Code bearbeiten), siehe `ahsub/uiq-tracker` → `docs/KO-SYNC-AUTH.md` §5.

Änderungen am Worker bitte nur in ko-aggregator vornehmen. Ein Push in dieses Repository hat keine Wirkung auf den laufenden Worker.
