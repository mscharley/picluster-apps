# Infrastructure

This folder has an app of apps folder in `/apps` with each individual app getting it's own folder.

## Kubernetes core

### Flannel

This will configure flannel for use as the network plugin for Kubernetes.

## Storage

### NFS

NFS has support for use as a storage class, which means it can be dynamically created to service any PVC request.

### iSCSI

iSCSI support is baked into Kubernetes, but it doesn't support being used as a storage class. This means you must preprovision the block devices and format them before use. You can preprovision a named block of devices and use them like a storage class.

Personally, I only use iSCSI for postgresql databases, with the operator configured to backup the instances to an NFS-backed storage target. This means I don't need to worry about backups for the iSCSI devices themselves, which can be troublesome. For a Raspberry Pi running over a 1Gb/s link, the difference in performance is negligible but databases do gain benefits from having stricter control over files on disk.

### Versity S3 Gateway

Object storage for the backups of the databases. The gateway keeps objects as plain files on an NFS volume, so the NAS includes them in its snapshots and offsite backups. It is available only inside the cluster, at `http://versitygw.versitygw.svc:7070`.

The credentials of the root account are in the secret `versitygw-root`, with the keys `rootAccessKeyId` and `rootSecretAccessKey`.

Each application has its own account and its own bucket, and cannot read the buckets of other applications. To add an application, for example `freshrss`:

1. Make a key for the account, and seal it:

   ```
   kubectl create secret generic object-storage -n freshrss --dry-run=client -o yaml \
     --from-literal=ACCESS_KEY_ID=freshrss \
     --from-literal=ACCESS_SECRET_KEY="$(openssl rand -hex 32)" \
     | kubeseal -o yaml > object-storage.freshrss.sealed.yaml
   ```

2. Apply the sealed secret. Then make the account with the same key, and a bucket that it owns:

   ```
   kubectl -n versitygw exec deploy/versitygw -- versitygw admin --endpoint-url http://127.0.0.1:7070 \
     create-user --role user --access freshrss \
     --secret "$(kubectl -n freshrss get secret object-storage -o jsonpath='{.data.ACCESS_SECRET_KEY}' | base64 -d)"
   kubectl -n versitygw exec deploy/versitygw -- versitygw admin --endpoint-url http://127.0.0.1:7070 \
     create-bucket --bucket freshrss --owner freshrss
   ```

3. Check the result with the `list-users` and `list-buckets` commands of `versitygw admin`.

## Databases

### CloudNativePG

Runs PostgreSQL databases. The chart also installs the Barman Cloud plugin, which sends backups to the object storage. The plugin needs cert-manager.

To show a database in pgAdmin, add its name to `databases` in `/pgadmin/values.yaml`.

To test a restore, make a temporary copy of a database from its backup. This example is for FreshRSS. The copy uses NFS, so it does not take an iSCSI volume:

```
kubectl apply -n freshrss -f - <<'EOF'
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: restore-test
spec:
  instances: 1
  enablePDB: false
  # The same major version as the original.
  imageName: ghcr.io/cloudnative-pg/postgresql:17.12-minimal-trixie
  storage:
    storageClass: nfs-client
    size: 10Gi
  bootstrap:
    recovery:
      source: backup
  externalClusters:
    - name: backup
      plugin:
        name: barman-cloud.cloudnative-pg.io
        parameters:
          barmanObjectName: freshrss-db
          serverName: freshrss-db
EOF
```

Compare it with the original when `kubectl -n freshrss get cluster` shows that it is healthy. Then delete it with `kubectl -n freshrss delete cluster restore-test`.

### PGO

The previous operator for PostgreSQL. It stays until all databases run on CloudNativePG.

## Certificates

### cert-manager

Makes the certificates between CloudNativePG and the Barman Cloud plugin. Nothing else uses it yet.

## Networking

### Tailscale operator

Allows for exposing services from Kubernetes directly over Tailscale for simple remote access.

### MetalLB

MetalLB is included for exposing services on dedicated IP addresses to the local network of the cluster.

### Traefik

A more advanced full Ingress option for exposing HTTP services on the local network of the cluster. Traefik is exposed on the local network using MetalLB under the hood.
