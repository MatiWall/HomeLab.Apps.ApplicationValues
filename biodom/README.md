# biodom

biodom.dk on the cluster: the nginx frontend, the NestJS backend for the contact form, and the volume with the PDFs.

It has its own templates and does not use `deployment-template`, because that chart cannot mount a volume or set environment variables from a secret.

| File | What it is |
|---|---|
| `values.yaml` | Image names and tags, the local address, where the documents are |
| `templates/frontend.yaml` | Frontend pod and the service `biodom-frontend` on port 80 |
| `templates/backend.yaml` | Backend pod and the service `backend` on port 3000 (the name nginx sends `/api/` to) |
| `templates/ingress.yaml` | `https://biodom.mw.local` with a certificate from `local-ca` |
| `templates/documents-volume.yaml` | NFS volume mounted in the frontend at `/srv/docs` |
| `templates/sealed-secret.yaml` | The Resend keys. Not in the folder until you make it (below). |

## Before the first sync

1. On the NFS server, create `/mnt/ext1/biodom-docs` and copy the contents of `media/docs` from the biodom repository into it.
2. Seal this in the sealing page and save the result as `templates/sealed-secret.yaml`:

   ```yaml
   apiVersion: v1
   kind: Secret
   metadata:
     name: biodom-backend-secrets
     namespace: biodom
   type: Opaque
   stringData:
     RESEND_API_KEY: <key from resend.com>
     RESEND_RECEIVER_EMAIL: <where the contact form is delivered>
     RESEND_SENDER_EMAIL: <an address on a domain verified in Resend>
   ```

   Without the secret the site works, and the contact form answers 503.
3. For the public address, add a public hostname in the Cloudflare dashboard under the `homelab` tunnel with the service `http://biodom-frontend.biodom.svc.cluster.local:80`.

## Images

Built by the `mwstack-pipeline` workflow from `mwstack-pipeline.yaml` in the biodom repository, as `biodom-frontend` and `biodom-backend`. The Argo CD image updater writes the newest tags into `values.yaml`.
