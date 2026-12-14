# delsafe-dotenv

Lightweight `.env` configuration parser and environment loader for **DelSafe**.

## Installation

```bash
delsafec pkg add delsafe-dotenv
```

## Quick Example

```delsafe
module app;

import delsafe_dotenv;

program Main;
var
    res: Result<DotEnv, DotEnvError>;
begin
    res := DotEnvParse(borrow "PORT=8080\nJWT_SECRET=\"change-me\"\n");
    if res.is_ok then
        let cfg := res.value;
        PrintLn("Port: %d", DotEnvGetInt(borrow cfg, borrow "PORT").value);
    end if;
end app.
```

## Testing

```bash
delsafec test --target=all
```
