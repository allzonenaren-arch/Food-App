
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t fooddeliveryapp:latest .'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying FoodDeliveryApp'

                sh '''
                    docker rm -f fooddeliveryapp || true

                    docker run -d \
                    --name fooddeliveryapp \
                    --restart unless-stopped \
                    -p 80:80 \
                    fooddeliveryapp:latest
                '''
            }
        }

        stage('Verify') {
            steps {
                sh 'docker ps'
                sh 'curl -f http://localhost/'
            }
        }
    }
}
