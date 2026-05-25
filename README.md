# GettheFlo Connector — Release-Kanal

Public-Repo für Auto-Updates der **[GettheFlo Connector.app](https://gettheflo.de/connector)**.

Quellcode bleibt privat — hier nur die signierten Binaries als Release-Assets.

## Update-Manifest

`latest.json` (im jeweils aktuellsten Release) wird vom Connector alle 60 Min gepollt:

```bash
curl -sL https://github.com/attendorn/gettheflo-connector-releases/releases/latest/download/latest.json | jq .
```

Format:
```json
{
  "version": "1.2.0",
  "tag": "v1.2.0",
  "url": "https://github.com/attendorn/gettheflo-connector-releases/releases/download/v1.2.0/connector-app-v1.2.0.dmg",
  "pub_date": "2026-05-25T09:21:34Z",
  "notes": "Release-Notes..."
}
```

## Download

Aktuelle Version: siehe [Releases](https://github.com/attendorn/gettheflo-connector-releases/releases/latest).
