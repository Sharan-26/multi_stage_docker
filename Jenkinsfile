pipeline {

    agent any

    environment {
        DOCKER_IMAGE = "kubesharan/multi-stage-docker-private"
        DOCKER_TAG = "latest"

        AWS_REGION = "ap-south-1"
        AWS_SECRET_ID = "dockerhub/credentials"
    }

    stages {

        stage('Build Docker Image') {
            steps {
                echo 'Building Multi-Stage Docker Image'

                sh '''
                    docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} .
                '''
            }
        }

        stage('Test Docker Image') {
            steps {
                echo 'Testing Docker Image'

                sh '''
                    docker run --rm ${DOCKER_IMAGE}:${DOCKER_TAG}
                '''
            }
        }

        stage('AWS Secrets Manager - Docker Login') {
            steps {
                echo 'Retrieving Docker Hub credentials from AWS Secrets Manager'

                sh '''
                    set +x

                    SECRET_JSON=$(aws secretsmanager get-secret-value \
                        --secret-id "$AWS_SECRET_ID" \
                        --region "$AWS_REGION" \
                        --query SecretString \
                        --output text)

                    DOCKER_USER=$(echo "$SECRET_JSON" | jq -r '.username')
                    DOCKER_PASS=$(echo "$SECRET_JSON" | jq -r '.password')

                    if [ -z "$DOCKER_USER" ] || [ -z "$DOCKER_PASS" ] || \
                       [ "$DOCKER_USER" = "null" ] || [ "$DOCKER_PASS" = "null" ]; then
                        echo "Docker Hub credentials are missing from AWS Secrets Manager"
                        exit 1
                    fi

                    printf '%s' "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                    unset SECRET_JSON DOCKER_USER DOCKER_PASS
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Pushing image to private Docker Hub repository'

                sh '''
                    docker push ${DOCKER_IMAGE}:${DOCKER_TAG}
                '''
            }
        }

        stage('Docker Cleanup') {
            steps {
                echo 'Cleaning unused Docker images and build cache'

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
            echo 'Pipeline completed'
        }
    }
}

