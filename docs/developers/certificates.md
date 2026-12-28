# Certificates

**Stalwart reads its certificate from files, which come from the secret `stalwart-tls`.** The secret belongs to the
overlay, which has cert-manager write it. `deploy/base/stalwart.yaml` mounts it at `/etc/stalwart/tls`, and the
[site plan](installation.md#the-site-plan) points Stalwart at the files.

The secret is optional in the base, so Stalwart starts without it.

The certificate is for the server's public name. The application reaches the server by another one, see
[The name on the certificate](sending.md#the-name-on-the-certificate).

## Renewal

**A certificate read from files is only read again on request.** So the CronJob `stalwart-reload-certificates` in
`deploy/base/reload-certificates.yaml` asks for it regularly, by its `schedule`, and a renewed certificate is picked up at the
next run. Without a certificate from files the job does nothing.

## In our installation

The certificate of Stalwart's ingress is the one it serves on the mail ports too, see
[The certificate](https://github.com/vevcom/vivat/blob/main/docs/developers/mail/index.md#the-certificate) in vivat.

## In development

The certificates are self-signed, so a client has to be told to accept them. The webmail uses the plain listener on
port 8080.
