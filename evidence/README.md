# Evidence

Final screenshots for the DynamoDB version, taken on Floci on 27 Nov 2026.
API: `http://04149cf3a7.execute-api.localhost.floci.io:4566`.

The CLI images are the real command output, saved as text first (the `.txt` next to
each image) and then drawn as a terminal window. No image shows a token, password,
secret value, the Calendarific key or a `token_hash`.

| File | What it proves |
|---|---|
| `dynamodb-tables.png` (`dynamodb-tables-list.txt`) | All tables exist on Floci: my Favorites, Alerts, Holidays, ProcessedEvents and the shared Users, Sessions, Routes, Stops, Trips, TripStops. |
| `dynamodb-favorites-items.png` | The Favorites table holds saved stops, including parent1's (`11111111-...`). Only id, user_id, route_id, stop_id, created_at are shown. |
| `lambda-env-no-secrets.png` | The Lambda settings hold only the secret's name (`SECRET_ID`) and the endpoint, no secret values. |
| `secrets-manager.png` | The secret `favorites-alerts/app` exists and is encrypted with my KMS key. Metadata only, no `get-secret-value`. |
| `kms-rotation.png` | My key `alias/favorites-alerts` is enabled and `KeyRotationEnabled` is true. |
| `sqs-queues.png` | The alerts queue has a redrive policy to `favorites-alerts-dlq` with `maxReceiveCount` 3. |
| `sqs-alert.png` | A `trip.cancelled` event sent to my queue became a cancel alert on parent1's Alerts page. |
| `cloudwatch-logs.png` | 5 requests with no token got 401 and each one wrote a `SECURITY denied` line to CloudWatch. |
| `cloudwatch-alarms.png` | The 3 alarms exist: lambda-errors, dlq-not-empty and security-denied, with their state. |
| `floci-apigateway.png` | The HTTP API has only my routes and stage throttling of 10 req/s with a burst of 20. |
| `floci-lambda.png` | The Lambda `favorites-alerts-api`: nodejs24.x, its own IAM role, 128 MB, 15 s timeout. |
| `jest-tests.png` | `npm test`: 10 suites, 92 of 92 tests pass. |
| `frontend-my-stops.png` | My stops works with a login from Ahmed's login page: a saved stop with its next bus, and the holidays. |
| `frontend-alerts.png` | Alerts works with the same login and shows the cancel alert. |

Older evidence (security tests `ST-01` to `ST-12`, `dynamodb-tables.txt` with the KMS
details, k6, theme and real-account screenshots, and `neon-version/`) is unchanged.
