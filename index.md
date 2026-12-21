# Nuclear Option Modding API

Generated API reference for Nuclear Option's public modding surface, extracted from
`Assembly-CSharp.dll`.

Scope is controlled by `filterConfig.yml`. It currently includes every public type and member
under `NuclearOption.*`; widen or narrow the regex to change coverage.

## Build

```powershell
docfx docfx.json
```

Output: `_site` (HTML). API metadata is also written as YAML in `api/`.
