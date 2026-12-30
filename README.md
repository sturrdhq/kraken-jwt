# jwt

Pure-Kraken JWT and JWK/JWKS library supporting `HS256`, `HS384`, `HS512`, and `EdDSA` (Ed25519) with constant-time signature verification, multi-audience `aud`, nested JSON claims, `crit` header enforcement, and `kid`-based JWKS key rotation.

## Add to a project

```sh
kraken add github.com/sturrdhq/kraken-jwt
```

## Example

```kraken
import "jwt"
import { Algorithm, Claims, Header, Jwk, JwkSet, SigningKey, Validation } from "jwt"

fn main() fails str {
    let seed = jwt.generate_ed25519_seed()
    let pub_key = jwt.ed25519_public_key(&seed)

    let claims = Claims.new()
        .sub("user-42")
        .iss("auth.example.com")
        .aud_many(&["api", "billing"])
        .expires_in(3600)
        .set_str("role", "admin")

    let hdr = Header.new(Algorithm.EdDsa).with_kid("key-2027-01")
    let token = try jwt.sign(&hdr, &claims, &SigningKey.from_ed25519_seed(seed))

    let jwks = JwkSet.new([Jwk.from_ed25519_public(str("key-2027-01"), &pub_key)])
    let val = Validation.new(Algorithm.EdDsa)
        .issuer("auth.example.com")
        .any_audience(&["billing"])
        .require_exp()
        .max_age(3600)
    let verified = try jwt.verify_with_jwks(&token, &jwks, &val)
    print(verified.claims.sub else "")
}
```

## Features

- Algorithms: `HS256`, `HS384` (pure-Kraken FIPS 180-4 SHA-384 + HMAC-SHA384), `HS512`, and `EdDSA` (Ed25519). Always rejects `alg=none` and enforces the verifier's allowed algorithm list.
- RFC 7517 / RFC 8037 `Jwk` and `JwkSet` (`OKP` / `Ed25519` and `oct`) with JSON serialization, parsing, `kid` lookup, and `verify_with_jwks`.
- RFC 7519 `Claims` supporting both single-string and array `aud`, plus lossless nested JSON objects/arrays via `set_json` / `get_json`.
- RFC 7515 `crit` critical header rejection, `typ` enforcement, `allowed_algs`, `any_issuer`, `any_audience`, `require_claims`, `max_age`, `validate_iat`, and `leeway`.
