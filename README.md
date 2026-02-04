# ssh-revoke-id

One day my brain formed a thought:

> "We have ssh-copy-id what about ssh-revoke-id"

This script searches the remote host for the public key of the private/public keyfile you provide, and then attempts to delete it (with confirmation)

## Usage

```bash
ssh-revoke-id <remote_host> <keyfile>
```

To remove without confirmation:

```bash
yes | ssh-revoke-id <remote_host> <keyfile>
```