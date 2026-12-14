# delsafe-jwt

RFC 7519 **JSON Web Token (HS256)** claims builder, signer, and verifier for **DelSafe** — pure DelSafe with 64-bit timestamps and constant-time signature checks.

## Installation

```bash
delsafec pkg add delsafe-jwt
```

## Quick Example

```delsafe
module app;

import delsafe_jwt;
import DateTime;

program Main;
var
    claims: JwtClaims;
    token: String;
    opts: JwtVerifyOptions;
begin
    claims := WithIssuer(borrow NewClaims(borrow "user_1"), borrow "auth.local");
    claims := WithTtlSeconds(borrow claims, UnixSecondsNow(), 3600 as Int64);

    token := SignHS256(borrow claims, borrow "my-secret");
    opts := DefaultVerifyOptions();
    opts.expected_iss := "auth.local";

    let res := VerifyHS256(borrow token, borrow "my-secret", borrow opts);
    if res.is_ok then
        PrintLn("Verified subject: %s", res.value.sub);
    end if;
end app.
```

## Testing

```bash
delsafec test --target=all
```
