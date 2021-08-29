## Database schema

**records** table

| Column name   | Data type | Not null | Auto increment | Description                              |
|---------------|-----------|----------|----------------|------------------------------------------|
| id            | INTEGER   | Y        | Y              |                                          |
| hash          | VARCHAR   | Y        |                | SHA256 hash of a downloaded phishing kit |
| url           | TEXT      | Y        |                |                                          |
| hostname      | VARCHAR   | Y        |                |                                          |
| filename      | VARCHAR   | Y        |                |                                          |
| filesize      | INTEGER   | Y        |                |                                          |
| headers       | JSON      | Y        |                |                                          |
| mime_type     | VARCHAR   | Y        |                |                                          |
| downloaded_as | VARCHAR   | Y        |                | Path of a downloaded phishing kit        |
| created_at    | DATETIME  | Y        |                |                                          |
| updated_at    | DATETIME  | Y        |                |                                          |
