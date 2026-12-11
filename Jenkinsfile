pipeline {

    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        REPO_URL = 'https://github.com/GHULAMMUSTAFA-DEV-tech/Test-pip.git'
        BRANCH = 'main'
        IMAGE_NAME = 'mywebsite'
        CONTAINER_NAME = 'mywebsite'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: "${BRANCH}",
                    url: "${REPO_URL}"
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t mywebsite:latest .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker stop mywebsite || true'
                sh 'docker rm mywebsite || true'
            }
        }

        stage('Run New Container') {
            steps {
                sh '''
                    docker run -d \
                    --name mywebsite \
                    -p 8081:80 \
                    --restart unless-stopped \
                    mywebsite:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                sh 'curl -f http://localhost:8081'
            }
        }
    }
}