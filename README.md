# jwt

Pure-Kraken JWT and JWK/JWKS library with a simple everyday API (`jwt.create`, `jwt.check`, `jwt.encode`/`jwt.decode` for plain structs, `jwt.sign_map`) and full advanced features (`HS256`/`HS384`/`HS512`/`EdDSA`, `Validation`, `crit` header enforcement, multi-audience `aud`, nested JSON claims, and `JwkSet` key rotation).

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-jwt
```

## Everyday example

```kraken
import "jwt"

struct AuthPayload { sub: str, role: str }

fn main() fails jwt.JwtError {
    // Sign and verify any plain struct in two lines
    let token = try jwt.encode_ttl(&AuthPayload(sub: "user-42", role: "admin"), "my-secret", 3600)
    let user: AuthPayload = try jwt.decode(&token, "my-secret")
    print(user.sub, user.role)

    // Or quick map / subject helpers
    let simple = try jwt.create("user-42", "my-secret", 3600)
    let claims = try jwt.check(&simple, "my-secret")
    print(claims.sub else "")
}
```

## Features

- **Simple front door:** `jwt.create(sub, secret, ttl)`, `jwt.sign_map(&map, secret, ttl)`, `jwt.check(&token, secret)`, and direct struct `jwt.encode(&val, secret)` / `jwt.encode_ttl(&val, secret, ttl)` / `jwt.decode[T](&token, secret)`.
- **Full RFC 7515 / 7517 / 7519 / 8037 support:** `HS256`, `HS384` (pure-Kraken SHA-384), `HS512`, `EdDSA` (Ed25519), `Jwk`/`JwkSet`/`verify_with_jwks`, `crit` header rejection, multi-audience `aud`, nested JSON claims, `max_age`, `validate_iat`, `allowed_algs`, `any_issuer`, `any_audience`, and `require_claims`.

## What it refuses

- **An empty secret**, for signing and for checking. It usually means that a setting is missing, and anybody could make a valid token.
- **A token without an expiry.** `Validation.new(..).allow_no_expiry()` accepts one if you really need it. Until 0.3, such tokens were accepted by default. For the same reason, `jwt.encode` needs a struct with an `exp`; `jwt.encode_ttl` adds one.
- **A custom claim with the name of a registered one**, such as `.set_int("exp", ..)` or an `exp` in `jwt.sign_map`. Until 0.3, the name was then twice in the token, and the later value counted.
- **A token with a claim that is in it twice.**

## License

[MIT](LICENSE)
