## Requirements

- Runtime:
  - Ruby (2.7+ / 3.0+)
- Database:
  - SQLite3
  - PostgreSQL (v12)
  - MySQL (v8)

## Installation

```bash
gem install miteru
``` 

If you want to use MySQL or PostgreSQL instead of SQLite3, please install a gem for that by yourself.

```bash
# MySQL
$ gem install mysql2

# PostgreSQL
$ gem install pg
```

## Docker

```bash
$ git clone https://github.com/ninoseki/miteru
$ cd miteru
$ docker build docker -t miteru

# auto-download phishing kit(s) into the host machines's /tmp directory
$ docker run --rm -v /tmp:/tmp miteru execute --auto-download
```