# Goal
Move from manually running Capistrano locally to automatically running it on merge to master branch using Github Actions.

# Setup
1. Copy code here [Github Actions Capistrano](https://github.com/LightningFF/deploy/blob/main/github-actions-capistrano.yml) and save it in your repo under: `.github/workflows/deploy.yml`
2. Replace `*example.com` with your server address
3. ssh to your server: `ssh user@host`
4. cd into the ssh directory: `cd ~/.ssh/`
5. Generate an ssh-key: `ssh-keygen -t rsa -b 4096 -C "user@email.com"`
    1. When asked for the filename, use `github-actions` rather than the default `id_rsa`
    2. Make sure no passphrase is used
6. Authorize the public key for your server: `cat github-actions.pub >> authorized_keys`
7. On your project's Github repository, go to Settings -> Secrets -> New Repository Secret
    1. Set `SSH_KEY` as name
    2. Copy text from `github-actions` and paste into value
8. Repeat previous step to store another key
    1. Set `SSH_HOST` as name
    2. Set value to be the IP address of your server (i.e. 11.22.33.44)
9. Push `deploy.yml` code to your repo.

That's it! Now anytime you push changes to your main branch, capistrano is automatically run and deploys code to your servers.
