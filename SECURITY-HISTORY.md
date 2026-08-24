# Secret-History Verification

Payment integrations require more than deleting secrets from the current branch. Git retains earlier file versions, so a credential or private key that was committed once must be treated as compromised until it is rotated—even after history is rewritten.

## Repository policy

This repository must not contain:

- merchant application secrets;
- fabric access credentials;
- RSA/EC/OpenSSH private keys;
- production callback signing secrets;
- live tokens, passwords, certificates, or personal customer data.

Runtime values belong in environment variables, a protected filesystem path, or a secret manager. Example files contain names and placeholders only.

## Continuous verification

The `Security and PHP Quality` workflow:

1. checks out complete Git history (`fetch-depth: 0`);
2. runs Gitleaks across the repository and reachable history;
3. rejects tracked private-key file extensions;
4. lints all PHP source files.

A pull request must not merge while this workflow reports a finding.

## Local verification

Run an all-history scan before publishing a change that touches credentials or key handling:

```bash
gitleaks git . --log-opts="--all" --redact
```

Also inspect tracked key-like files:

```bash
git ls-files '*.pem' '*.key' '*.p12' '*.pfx'
```

## Response to a real finding

1. Revoke or rotate the exposed credential immediately. Do this first; rewriting Git history does not invalidate a copied secret.
2. Identify the first and last affected commits and any forks, build artifacts, logs, or releases that may contain the value.
3. Remove the secret from the working tree and replace it with runtime configuration.
4. Rewrite reachable history with an approved tool such as `git filter-repo`.
5. Force-push only after coordinating with collaborators, then require them to re-clone or carefully reset.
6. Re-run a full-history scan and verify the replacement credential is not present.
7. Record the incident and rotation without publishing the secret itself.

## Scope statement

A passing automated scan is evidence that known secret patterns were not detected in reachable history; it is not proof that a credential was never shared elsewhere. Merchant credentials should still follow a defined rotation schedule and least-privilege policy.
