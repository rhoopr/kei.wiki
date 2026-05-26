# `--auth-only`

This flag was removed in v0.20.

Use [`kei login`](Login) to authenticate or refresh the saved session without starting a sync.

```sh
kei login
```

For headless 2FA:

```sh
kei login get-code
kei login submit-code 123456
```

## Related

- [`login`](Login)
- [Authentication](Authentication)
