# Accessing Winston

Winston is accessible via SSH from within the LSE network.

## SSH from within the LSE network

```bash
ssh <username>@<host-provided-by-admin>
```

!!! note
    Replace `<username>` and `<host-provided-by-admin>` with the details provided when your account was created.
    If you were given an SSH key, add `-i /path/to/key` to the command.

## First login

Your account comes with a temporary password. You will be asked to change it the first time you log in, and then disconnected. Log in again with your new password.

## Access from outside LSE (VPN)

To access Winston off-campus, connect to the [LSE VPN](https://info.lse.ac.uk/staff/divisions/dts/help/guides-faqs/IT-remote-access/internal/LSE-VPN) (the link needs an LSE login) and use SSH as normal.
