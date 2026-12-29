# jwt

JWT signing and verification for Kraken supporting `HS256`, `HS512`, and `EdDSA` (Ed25519) with constant-time signature checks and standard RFC 7519 claim validation.

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-jwt
```

## Example

```kraken
import "jwt"
import { Algorithm, Claims, Validation, VerifyingKey } from "jwt"

fn main() fails str {
    let claims = Claims.new()
        .sub("user-42")
        .iss("myapp")
        .expires_in(3600)
        .set_str("role", "admin")

    let token = try jwt.sign_hs256(&claims, "my-secret")
    let verified = try jwt.verify(
        &token,
        &VerifyingKey.from_secret("my-secret"),
        &Validation.new(Algorithm.Hs256).issuer("myapp").require_exp(),
    )
    print(verified.claims.sub else "", verified.claims.get_str("role") else "")
}
```

## Features

- Algorithms: `HS256`, `HS512`, and `EdDSA` (Ed25519 via `std/crypto`). Rejects `alg=none` and enforces the verifier's expected algorithm.
- Typed `Claims` with standard `sub`, `iss`, `aud`, `exp`, `nbf`, `iat`, `jti` plus custom string/int/float/bool claims.
- `Validation` with clock-skew `.leeway(secs)`, `.require_exp()`, `.issuer(...)`, `.audience(...)`, `.subject(...)`, and `.at_time(...)` for deterministic tests.
- `decode_unverified_header(token)` for `kid`-based key rotation lookups.
