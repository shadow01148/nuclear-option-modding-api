# Nuclear Option Modding API

Generated API reference for Nuclear Option's public modding surface, extracted from
`Assembly-CSharp.dll`.

Scope is controlled by `filterConfig.yml`. It currently includes everything under
`NuclearOption.ModdingApi`; widen the regex to cover more namespaces.

## Build

```powershell
docfx docfx.json
```

Output: `_site` (HTML). API metadata is also written as YAML in `api/`.
