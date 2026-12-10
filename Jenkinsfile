
pipeline {
    agent any

    environment {
        ENV_FILE = '/etc/college-dashboard/.env'
        APP_DIR = 'college-dashboard-docker'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Build Docker Images') {
            steps {
                dir("${APP_DIR}") {
                    sh 'docker compose --env-file "$ENV_FILE" build'
                }
            }
        }

        stage('Deploy Application') {
            steps {
                dir("${APP_DIR}") {
                    sh 'docker compose --env-file "$ENV_FILE" up -d'
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                sh 'docker compose --env-file "$ENV_FILE" -f "${APP_DIR}/docker-compose.yml" ps'
                sh 'curl -fsS http://localhost/api/health'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }
        failure {
            echo 'CI/CD Pipeline failed. Check Console Output.'
        }
    }
}

