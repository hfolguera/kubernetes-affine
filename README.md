# kubernetes-affine

Repository to deploy AFFiNE on a Kubernetes cluster using manifests.

AFFiNE is a workspace for documents, whiteboards and knowledge management. This deployment uses an external PostgreSQL database and Redis instance, with persistent volumes for uploaded files and the server private key. Application settings are managed through the AFFiNE Admin Panel.

## Deployment

### Create the database

Connect to the PostgreSQL instance:

```sh
kubectl exec -it -n postgres deployment/postgres16-pgvector -- psql -U postgres
```

Create the AFFiNE user and an empty database:

```sql
CREATE USER affine PASSWORD '<PASSWORD>';
CREATE DATABASE affine OWNER affine;
```

### Create initial resources

Create the namespace and database connection Secret. Replace the password with its URL-encoded value:

```sh
kubectl apply -f affine-namespace.yaml
kubectl create secret generic affine-secrets -n affine \
  --from-literal=database-url='postgresql://affine:<URL_ENCODED_PASSWORD>@postgres16-pgvector.postgres.svc.calfolguera.com:5432/affine'
kubectl apply -f affine-pvc.yaml
```

Redis must be available at `redis.redis.svc.calfolguera.com`. Modify `REDIS_SERVER_HOST` in both the server and migration containers if required.

### Deploy AFFiNE

Apply the deployment and service:

```sh
kubectl apply -f affine-deployment.yaml
kubectl apply -f affine-service.yaml
kubectl rollout status deployment/affine -n affine
```

The `affine-migration` init container runs the database migrations before the AFFiNE server starts.

## Post deployment tasks

Publish the service through your HTTPS ingress using your AFFiNE hostname. An ingress manifest is not included in this repository.

For local access:

```sh
kubectl port-forward -n affine service/affine 3010:3010
```

Open [http://localhost:3010](http://localhost:3010) to complete the initial administrator setup.

## Configuration

Open the AFFiNE Admin Panel at `https://<AFFINE_HOSTNAME>/admin/settings` to configure the server. Set the server external URL to the public HTTPS address used to open AFFiNE.

Settings saved in the Admin Panel are stored in PostgreSQL and are included in database backups.

### Authentik OIDC

Create an OAuth2/OpenID Connect application/provider in Authentik. Select a signing key and configure the strict authorization redirect URI:

```text
https://<AFFINE_HOSTNAME>/oauth/callback
```

In AFFiNE, go to **Admin Panel > Settings > OAuth** and enter the following under **OIDC OAuth provider config**:

```json
{
  "args": {},
  "issuer": "https://authentik.calfolguera.freemyip.com/application/o/<APPLICATION_SLUG>/",
  "clientId": "<CLIENT_ID>",
  "clientSecret": "<CLIENT_SECRET>"
}
```

Match the issuer to Authentik's discovery document. If Authentik resolves to a private address, add `"allowPrivateNetwork": true` to this provider configuration.

Save the changes and test **Continue with OIDC** in a separate browser session using the public HTTPS URL.

## Upgrade

Read the target release notes and create a full backup before upgrading.

Update both image references in `affine-deployment.yaml` to the same explicit release tag: `affine-migration` and `affine`. A restart with the existing `stable` tag can reuse a cached image.

Stop AFFiNE before applying the updated deployment:

```sh
kubectl scale deployment/affine -n affine --replicas=0
kubectl wait --for=delete pod -l app=affine -n affine --timeout=120s
kubectl apply -f affine-deployment.yaml
kubectl rollout status deployment/affine -n affine --timeout=300s
```

The manifest restores one replica and runs migrations automatically. Verify login, existing workspaces, document editing and uploads. Returning to an older image may also require restoring the matching database and PVC backups.

## Backup

Back up the PostgreSQL database, `affine-data-pvc` and `affine-conf-pvc` together. The `affine-conf-pvc` volume contains the server private key (`private.key`). Server settings and OIDC credentials saved in the UI are stored in PostgreSQL.

Stop AFFiNE to create a consistent backup:

```sh
kubectl scale deployment/affine -n affine --replicas=0
kubectl wait --for=delete pod -l app=affine -n affine --timeout=120s
```

Create a private backup directory outside this repository and dump the database:

```sh
BACKUP_DIR="../backups/affine-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP_DIR"
chmod 700 "$BACKUP_DIR"

kubectl exec -n postgres deployment/postgres16-pgvector -- \
  pg_dump -U postgres -d affine --format=custom > "$BACKUP_DIR/affine.dump"

kubectl exec -i -n postgres deployment/postgres16-pgvector -- \
  pg_restore --list < "$BACKUP_DIR/affine.dump"
```

Confirm both commands succeed. Save the manifests and database connection Secret:

```sh
cp affine-*.yaml "$BACKUP_DIR/"
kubectl get secret affine-secrets -n affine -o yaml > "$BACKUP_DIR/secrets.yaml"
```

While AFFiNE remains stopped, back up both PVCs using your storage snapshots or volume backup tool. A database dump alone does not include uploaded files or the private key. Keep the matching database, volume, manifest and Secret backups together in secure storage outside the cluster.

Restart AFFiNE after all backups finish:

```sh
kubectl scale deployment/affine -n affine --replicas=1
kubectl rollout status deployment/affine -n affine
```

## Restore

Stop AFFiNE and restore the matching PVC backups. Keep the original database and volumes until the restore has been verified.

Create a separate empty database owned by `affine`, then restore the database dump:

```sh
kubectl exec -i -n postgres deployment/postgres16-pgvector -- \
  pg_restore -U postgres --role=affine --no-owner --no-privileges \
  --exit-on-error -d '<EMPTY_DATABASE>' < "$BACKUP_DIR/affine.dump"
```

Update `database-url` in `affine-secrets` to point to the restored database. The restored database includes the server settings and OIDC configuration saved in the UI. Start AFFiNE:

```sh
kubectl scale deployment/affine -n affine --replicas=1
kubectl rollout status deployment/affine -n affine
```

Verify administrator access, workspaces and uploaded files before removing the original data.

## Logs

Check migration and server logs:

```sh
kubectl logs -n affine deployment/affine -c affine-migration
kubectl logs -n affine deployment/affine -c affine
```

## References

- [AFFiNE configuration](https://docs.affine.pro/self-host-affine/install/configuration)
- [Authentik integration](https://integrations.goauthentik.io/chat-communication-collaboration/affine/)
- [Upgrade](https://docs.affine.pro/self-host-affine/install/upgrade)
- [Backup and restore](https://docs.affine.pro/self-host-affine/administer/backup-and-restore)
