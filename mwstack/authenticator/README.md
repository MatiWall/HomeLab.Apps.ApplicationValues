# mwstack-authenticator

## The secret

`secrets.enable` mounts the secret `mwstack-authenticator-secrets` as `/app/secrets.yaml`. Without it the pod does not start, so add it before or together with the values.

Fill in the values, seal this at https://sealedsecrets.mw.local and save the result as `templates/sealed-secret.yaml`. Never commit the unsealed version.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mwstack-authenticator-secrets
  namespace: mwstack
type: Opaque
stringData:
  secrets: |
    db_password: <database password>
    jwt_secret_key: <at least 32 characters>
    password_reset_token: <random, at least 32 characters>
    resend_token: <key from resend.com>
    initial_admin_email: <the account that becomes the first admin>
```

`jwt_secret_key` must be the same as in `fittracker/fittracker-backend`. Change and deploy both together, or logins fail.
