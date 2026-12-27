## Configuration Variables (Convars)

| Convar | Side | Type | Default | Description |
|--------|------|------|---------|-------------|
| `jo_libs:emit:allowUndeclared` | <Badge type="server" text="Server" /> | String | `off` | `on` to relay the events not declared with `jo.emit.registerDispatch` (unsafe, temporary compatibility) |
| `jo_libs:emit:bps` | <Badge type="shared" text="Shared" /> | Integer | `20000` | Default bit/s for latent events |