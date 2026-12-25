# mwstack-fittracker-backend

## The secret

`secrets.enable` mounts the secret `mwstack-fittracker-backend-secrets` as `/app/secrets.yaml`. Without it the pod does not start, so add it before or together with the values.

Fill in the values, seal this at https://sealedsecrets.mw.local and save the result as `templates/sealed-secret.yaml`. Never commit the unsealed version.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mwstack-fittracker-backend-secrets
  namespace: fittracker
type: Opaque
stringData:
  secrets: |
    db_password: <database password>
    jwt_secret_key: <same as in mwstack/authenticator>
```

`jwt_secret_key` must be the same as in `mwstack/authenticator`. Change and deploy both together, or logins fail.
