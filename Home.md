# docker example 

This is a template for docker image and its deployment (using docker compose) for armv6 and x86. It contains:
- Dockerfile template for image.
- Docker compose file template for deployment.
- gitbook template for github page.
- travis file template for CI.

You can use this project to quick start your docker image project with the following outcome,

* It sets up local build process
* It sets up travis build process

# How to use

### Download and unzip
- Go to the [release page](https://github.com/ChineseTeapot/docker-example/releases)
- Select the latest release and click to download
- Unzip the template
```bash
unzip docker-example-[version].zip -d [project]
```

### Init git
```bash
cd [project]/
git init
git add -A
git commit -m "add docker image template"
git remote add origin https://github.com/OWNER/REPO.git
git push -u origin master
```

### Set the `OWNER` and `REPO` with your github user and project
```bash
./set_owner_repo [OWNER] [REPO]
```

### Set dockerhub account
```bash
vim .env
```
Modify the `DOCKER_USER` and `DOCKER_PASS` with your docker account information.
```bash
./set_docker_account
```

### Set github release api key
Go to github and get a token.
```bash
./set_release_api_key [token]
```
Modify the indentation like below:
```yaml
- provider: releases
  prerelease: true
  skip_cleanup: true
  file_glob: true
  api_key:
    secure: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
  file: "./*.zip"
  on:
    tags: true
    repo: [OWNER]/[REPO]
    all_branches: true
```

### Specify develop local build usage

Till now, you can validate by

* Local build process
  - Create docker image by `make mk-image ARCH=x86` or `make mk-image ARCH=armv6`
  - Create gitbook by `make mk-book`
  - Create deployment by `make mk-deployment VERSION=0.1.0`

* Local clean process
  - Delete docker image by `make clean-image ARCH=x86` or `make clean-image ARCH=armv6`
  - Delete gitbook result by `make clean-book`
  - Delete deployment result by `make clean-deployment VERSION=0.1.0`

### Write the image dockerfile and the image deployment

### Travis build

- specify the docker hub account info
  * `travis login`
  * `travis enable`
  * Change `.env` by setting `DOCKER_USER` and `DOCKER_PASS`
  * `./set_docker_account`

- specify the github account info
  gihub account and dockerhub account

- Push code to remote branch develop or master :
    - Build image
    - Push the image to docker hub and tag it with branch name
- Push a tag to remote
    - Build image
    - Push the image to docker hub and tag it with the git tag
    - Build the deployment
    - Publish the tag to a prerelease and push the deployment to this prerelease

