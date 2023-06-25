```sh
export WEBHOOK_URL=...
gcloud compute instances create-with-container bot-server \
  --project=hagiyama --zone=us-west1-b --machine-type=e2-micro \
  --image=projects/cos-cloud/global/images/cos-stable-105-17412-101-24 \
  --boot-disk-type=pd-standard --boot-disk-device-name=instance-1 \
  --container-image=us-west1-docker.pkg.dev/hagiyama/hagiyama/bot:latest \
  --container-restart-policy=always --container-env=WEBHOOK_URL=$WEBHOOK_URL
```