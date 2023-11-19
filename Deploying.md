This outlines steps we take to deploy a beep to production-like environments. 🚀 

1. Create new Github Environment
2. Create Kubernetes Cluster
3. Create Database
4. Create Redis Instance
5. Configure Secrets in Github
6. Create new Github Actions workflow
7. Deploy to Kubernetes by pushing to specified branch
    - After the `beep` namespace has been created, you must add a TLS secrets so that the Linode NodeBalancer can deploy
    - Generate a cert with `sudo certbot certonly --manual --preferred-challenges=dns --email banks@nussman.us --server https://acme-v02.api.letsencrypt.org/directory --agree-tos -d api.dev.ridebeep.app`
    - Set cert in Kubernetes `sudo kubectl --kubeconfig ~/Downloads/dev-kubeconfig.yaml create secret tls cert --cert /etc/letsencrypt/live/api.dev.ridebeep.app/fullchain.pem --key /etc/letsencrypt/live/api.dev.ridebeep.app/privkey.pem --namespace beep`
9. Update Cloudflare to point to Linode NodeBalancer