# Docker Multi-Stage Build with Jenkins and Private Docker Hub

## Project overview

This project builds a multi-stage Docker image, tests it through
Jenkins, pushes it to a private Docker Hub repository, then pulls that
image to build and run a second image.

## Prerequisites

-   Ubuntu EC2 instance with Docker and Git installed.
-   Jenkins installed and able to run Docker commands.
-   GitHub repository and Docker Hub account.

Check installations:

``` bash
docker --version
git --version
sudo systemctl status docker
sudo systemctl status jenkins
```

If Jenkins does not have Docker access:

``` bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
sudo -u jenkins docker ps
```

> Docker group membership grants root-equivalent privileges. Grant it
> only to trusted users.

## 1. Original multi-stage Dockerfile

Create `Dockerfile`:

``` dockerfile
FROM ubuntu:latest AS builder
WORKDIR /app
RUN echo "Multi-Stage build is Successfull" > message.txt

FROM ubuntu:latest AS final
WORKDIR /app
COPY --from=builder /app/message.txt .
CMD ["cat", "message.txt"]
```

-   `builder`: Creates `message.txt`.
-   `final`: Starts a clean stage and copies only `message.txt` from the
    builder.
-   `CMD`: Prints the message when the container runs.

Build and test:

``` bash
cd ~/multi_stage_docker
docker build -t kubesharan/multi-stage-docker:latest .
docker run --rm kubesharan/multi-stage-docker:latest
```

Expected output: `Multi-Stage build is Successfull`

## 2. Create a private Docker Hub repository

Create a private repository named `multi-stage-docker-private` under the
`kubesharan` namespace.

Image name used below:

``` text
kubesharan/multi-stage-docker-private:latest
```

Alternatively, make the existing `kubesharan/multi-stage-docker`
repository private. If you choose this option, replace
`multi-stage-docker-private` with `multi-stage-docker` wherever it
appears below.

Generate a Docker Hub Personal Access Token with **Read & Write**
permission. Keep the token secret; do not commit it to Git.

## 3. Configure Jenkins credentials

In Jenkins, go to **Manage Jenkins → Credentials → System → Global
credentials → Add Credentials**.

-   Kind: **Username with password**
-   Username: Docker Hub username
-   Password: Docker Hub access token
-   ID: `dockerhub-creds`

If this credential ID already exists, verify or update it rather than
creating a duplicate.

## 4. Jenkins pipeline

Set the image name and tag in the Jenkinsfile:

``` groovy
environment {
    DOCKER_IMAGE = "kubesharan/multi-stage-docker-private"
    DOCKER_TAG = "latest"
}
```

Use these stages in the pipeline:

``` groovy
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "kubesharan/multi-stage-docker-private"
        DOCKER_TAG = "latest"
    }

    stages {
        stage('Build') {
            steps {
                sh 'docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} .'
            }
        }

        stage('Test') {
            steps {
                sh 'docker run --rm ${DOCKER_IMAGE}:${DOCKER_TAG}'
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }

        stage('Push') {
            steps {
                sh 'docker push ${DOCKER_IMAGE}:${DOCKER_TAG}'
            }
        }

        stage('Cleanup') {
            steps {
                sh '''
                    docker image prune -f
                    docker builder prune -f
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
```

Configure the Jenkins job to use **Pipeline script from SCM**, select
your GitHub repository and branch, and set the script path to
`Jenkinsfile`. Run the job and check Console Output for successful
build, test, login, and push stages.

## 5. Build a second image from the private image

Create `Dockerfile.private`:

``` dockerfile
FROM kubesharan/multi-stage-docker-private:latest
WORKDIR /app
CMD ["cat", "message.txt"]
```

`FROM` uses the private image as the base image. The file already exists
at `/app/message.txt` in that image.

Authenticate and pull the private image:

``` bash
docker login
docker pull kubesharan/multi-stage-docker-private:latest
```

Build the second image:

``` bash
docker build -f Dockerfile.private -t private-image-test:v1 .
```

-   `-f Dockerfile.private`: Selects the second Dockerfile.
-   `-t private-image-test:v1`: Names and tags the new image.
-   `.`: Sets the current directory as the build context.

Run and verify:

``` bash
docker images
docker run --name private-test-container private-image-test:v1
docker ps -a
```

Expected output: `Multi-Stage build is Successfull`

The container will normally show `Exited (0)` because `cat` finishes
after printing the message. To run the same container again:

``` bash
docker start -ai private-test-container
```

## 6. Commit the project to GitHub

``` bash
cd ~/multi_stage_docker
git status
git add Dockerfile Dockerfile.private Jenkinsfile README.md
git commit -m "Add private Docker image build and Jenkins pipeline"
git push origin main
```

## Workflow

``` text
GitHub → Jenkins → Build and test image
                  → Login to Docker Hub
                  → Push image to private repository
                  → Pull private image
                  → Build second image using Dockerfile.private
                  → Run container and verify output
```

## Common issues

  -----------------------------------------------------------------------
  Error or result                     Check
  ----------------------------------- -----------------------------------
  `pull access denied`                Repository name, private access
                                      permissions, and `docker login`.

  `unauthorized`                      Docker Hub username and valid
                                      access token.

  Jenkins cannot run Docker           Jenkins Docker group membership and
                                      service restart.

  Jenkins credential not found        Credential ID must be exactly
                                      `dockerhub-creds`.

  Push denied                         Token must have Read & Write
                                      permission; image namespace and
                                      repository must be correct.

  `Exited (0)`                        Expected: the `cat` command
                                      completed successfully.
  -----------------------------------------------------------------------

**Security:** Never store tokens in source files or Git. Use Jenkins
Credentials. On shared agents, be aware that `docker logout` can affect
other jobs using the same Docker configuration.
