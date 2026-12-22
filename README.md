# Gmail rule engine

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

Write rules in a JSON file, and it sorts your Gmail for you: add a label, archive, or mark mail as read or unread.

```json
{
  "match": "any",
  "rules": [{ "field": "sender", "predicate": "contains", "value": "news@example.com" }],
  "label": "READ"
}
```

`match` is `any` or `all`. A rule can look at the sender, the receiver or the subject.

## How it works

```mermaid
flowchart LR
  G[Gmail API] -->|gmailAi.py| D[(MySQL)]
  R[rules.json] --> E[rules.py]
  D --> E
  E -->|change labels| G
```

1. `gmailAi.py` signs in to Gmail and saves the sender, receiver, subject and date of your mail.
2. `rules.py` turns each rule into a database query and changes the labels on the mail it finds.

## Run it

Written in 2018 for Python 3 with `oauth2client`, which Google has since replaced.

1. Make your own OAuth client in the Google Cloud console and save it here as `client_secret.json`. Git ignores that file.
2. Load the table: `mysql gmail < gmail.sql`
3. `pip install google-api-python-client oauth2client mysql-connector-python python-dateutil`
4. Set `DB_PASSWORD`, then run `python gmailAi.py` and `python rules.py`.

## What I would do differently today

- Pass the rule values to MySQL as parameters. They go straight into the query now, so only use rules you wrote yourself.
- Read all of the mail in pages, not only the latest five.
