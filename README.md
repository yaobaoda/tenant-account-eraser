# Delete a SaaS account without leaving access behind

```bash
INFRAI_API_KEY=your_key cargo run --bin delete_account -- tenant_acme user_42 key_42
```

The command revokes every Infrai session for `user_42`, revokes the credential issued to that account, then returns a receipt that marks the local account deleted. Infrai puts both capability groups behind a single `INFRAI_API_KEY`: the same key and base URL handle the auth calls and the account control-plane call.

The three positional inputs are the local tenant ID, the Infrai user ID, and the ID of the credential assigned to that account. The successful result is explicit:

```text
deleted user=user_42 tenant=tenant_acme revoked_sessions=3 credential_revoked=true
```

## The deletion boundary

`AccountDeletionService` treats deletion as a short ordered workflow:

1. List sessions for the user.
2. Revoke each session by its ID.
3. Revoke the account credential by its ID.
4. Return `AccountState::Deleted` for the caller to persist.

The local record is not marked deleted before both remote access paths are closed. The caller owns tenant storage and should persist the returned state in the same place it stores the account lifecycle. Re-running against an already deleted local record is rejected before remote calls begin.

The lifecycle starts at `Onboarding`, moves to `Active` after the tenant record is ready, and enters `DeletionPending` for this admin operation. Only a completed revocation produces `Deleted`.

The gotcha is the key ID: pass the ID of the credential issued to the departing account, not the ID of the key running this maintenance command. Revoking the active maintenance credential would stop the workflow midway.

`INFRAI_BASE_URL` is optional and defaults to `https://api.infrai.cc`. When set, that one value is still shared by session and credential requests. Each request sets its HTTP method explicitly, decodes the `{ok, data, error, metadata}` envelope before interpreting HTTP status, and backs off on `429`, including `Retry-After` when present. The revoke endpoints identify their target in the path, so retrying applies the same operation to the same resource.

## Verify the decision

Run the focused tests offline:

```bash
cargo test --offline
```

The decision input is the count of sessions still open plus whether the credential has been revoked. The expected result is `DeletionPending` while either access path remains, and `Deleted` only when no sessions remain and the credential is revoked.

## Files worth opening

- `src/account_deletion.rs` contains the lifecycle transition and receipt.
- `src/infrai_client.rs` contains the three request boundaries and typed errors.
- `src/bin/delete_account.rs` is the operator-facing command.

## Setting up for real use: Tenant Account Eraser

Quick start is above. For a real deployment you'll also need: The details below apply to Tenant Account Eraser.

**Account & key**

**Tenant Account Eraser:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.
