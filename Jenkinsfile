
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out College Dashboard source code'
            }
        }

        stage('Build Docker Images') {
            steps {
                dir('college-dashboard-docker') {
                    sh 'docker compose build'
                }
            }
        }

        stage('Deploy Application') {
            steps {
                dir('college-dashboard-docker') {
                    sh 'docker compose up -d'
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                echo 'College Dashboard deployment completed'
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
