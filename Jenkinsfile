pipeline {
    agent any

    environment {
        IMAGE_NAME = 'ashik-cicd-app'
        CONTAINER_NAME = 'ashik-cicd-container'
        APP_PORT = '8080'
        COMPOSE_PROJECT_NAME = 'ci-cd-pipeline-automation'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Test') {
            steps {
                echo 'Validating application files'

                sh '''
                    test -f app/index.html
                    test -f Dockerfile
                    test -f docker-compose.yml
                    echo "Application files verified successfully"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:latest .
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker compose -p ${COMPOSE_PROJECT_NAME} up -d --build
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    docker ps
                    curl -f http://localhost:${APP_PORT}/
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check the build logs.'
        }
    }
}
