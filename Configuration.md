All the configuration can be done through environmental variables.

| Name                | Desc.              | Default               |
|---------------------|--------------------|-----------------------|
| `MITERU_DATABASE`         | Database URL       | `miteru.db` (SQLite3) |
| `SLACK_WEBHOOK_URL` | Slack webhook URL  |                       |
| `SLACK_CHANNEL`     | Slack channel name | `#general`            |
| `URLSCAN_API_KEY`   | urlscan.io API key |                       |

See the following each section for more details.

## Database settings

Miteru records findings in the database. SQLite3, PostgreSQL and MySQL are supported. (defaults to SQLite3)

You can set a database URL through the environment variable `MITERU_DATABASE`. (defaults to `miteru.db`)

- SQLite3: `{filepath}.db` or `sqlite://{filepath}.db`
- MySQL: `mysql2://username:password@host:3306/database`
- PostgreSQL: `postgres://username:password@host:5432/database`

## Slack notification

For using `--post-to-slack` feature, you should set the following environment variables:

- `SLACK_WEBHOOK_URL`: Your Slack Webhook URL.
- `SLACK_CHANNEL`: Slack channel to post a message (defaults to "#general").

## urlscan.io integration

If you are a urlscan.io Pro user, set your API key as an environment variable `URLSCAN_API_KEY`.

It enables you to subscribe the urlscan.io phish feed.