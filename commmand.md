kubectl apply --server-side -f https://raw.githubusercontent.com/external-secrets/external-secrets/main/deploy/crds/bundle.yaml


helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets \
    --namespace external-secrets \
    --create-namespace \
    --set installCRDs=true


    kubectl replace -f https://raw.githubusercontent.com/external-secrets/external-secrets/main/deploy/crds/bundle.yaml


    echo 'path "postgres/data/db-creds" { capabilities = ["read"] }' | vault policy write pg-custom-policy -


    vault policy write pg-custom-policy - <<EOF
path "postgres/*" {
  capabilities = ["read", "list"]
}
path "minio/*" {
  capabilities = ["read", "list"]
}
EOF