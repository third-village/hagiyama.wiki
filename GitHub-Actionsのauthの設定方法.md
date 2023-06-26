GitHub Actions上でログインするサービスアカウントを作成

https://github.com/google-github-actions/auth#setup

```sh
export PROJECT_ID=hagiyama
gcloud iam service-accounts create "github-actions" \
  --project "${PROJECT_ID}"
gcloud services enable iamcredentials.googleapis.com \
  --project "${PROJECT_ID}"
gcloud iam workload-identity-pools create "github-actions" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --display-name="Github Actions"
gcloud iam workload-identity-pools describe "github-actions" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --format="value(name)"
# 返ってきたIDをセット
export WORKLOAD_IDENTITY_POOL_ID=projects/96988220361/locations/global/workloadIdentityPools/github-actions
gcloud iam workload-identity-pools providers create-oidc "github-actions-provider" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --workload-identity-pool="github-actions" \
  --display-name="GitHub Actions provider" \
  --attribute-mapping="google.subject=assertion.sub,attribute.actor=assertion.actor,attribute.repository=assertion.repository" \
  --issuer-uri="https://token.actions.githubusercontent.com"
export REPO=third-village/hagiyama
gcloud iam service-accounts add-iam-policy-binding "github-actions@${PROJECT_ID}.iam.gserviceaccount.com" \
  --project="${PROJECT_ID}" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/${WORKLOAD_IDENTITY_POOL_ID}/attribute.repository/${REPO}"
gcloud iam workload-identity-pools providers describe "github-actions-provider" \
  --project="${PROJECT_ID}" \
  --location="global" \
  --workload-identity-pool="github-actions" \
  --format="value(name)"
```

Imageをpushする権限とGCEにデプロイする権限を追加

```
gcloud projects add-iam-policy-binding hagiyama \
  --member=serviceAccount:github-actions@hagiyama.iam.gserviceaccount.com \
  --role=roles/artifactregistry.writer
gcloud projects add-iam-policy-binding hagiyama \
  --member=serviceAccount:github-actions@hagiyama.iam.gserviceaccount.com \
  --role=roles/compute.instanceAdmin.v1
gcloud projects add-iam-policy-binding hagiyama \
--member=serviceAccount:github-actions@hagiyama.iam.gserviceaccount.com \
--role=roles/iam.serviceAccountUser
```