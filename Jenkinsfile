
pipeline {
    agent any

    environment {
        APP_DIR = 'college-dashboard-docker'
        IMAGE_DIR = '/var/lib/jenkins/k8s-images'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Build Backend Image') {
            steps {
                sh '''
                    docker build \
                    -t college-dashboard-docker-backend:latest \
                    "$APP_DIR/backend"
                '''
            }
        }

        stage('Build Frontend Image') {
            steps {
                sh '''
                    docker build \
                    -f "$APP_DIR/frontend/Dockerfile.k8s" \
                    -t college-frontend-k8s:latest \
                    "$APP_DIR/frontend"
                '''
            }
        }

        stage('Export Images') {
            steps {
                sh '''
                    mkdir -p "$IMAGE_DIR"

                    docker save college-dashboard-docker-backend:latest \
                    -o "$IMAGE_DIR/backend.tar"

                    docker save college-frontend-k8s:latest \
                    -o "$IMAGE_DIR/frontend.tar"
                '''
            }
        }

        stage('Import Images into K3s') {
            steps {
                sh '''
                    sudo -n /usr/local/sbin/jenkins-k3s-import
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    k3s kubectl --kubeconfig="$KUBECONFIG" \
                    apply -f kubernetes/

                    k3s kubectl --kubeconfig="$KUBECONFIG" \
                    rollout restart deployment/college-backend

                    k3s kubectl --kubeconfig="$KUBECONFIG" \
                    rollout restart deployment/college-frontend
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    k3s kubectl --kubeconfig="$KUBECONFIG" \
                    rollout status deployment/college-backend --timeout=180s

                    k3s kubectl --kubeconfig="$KUBECONFIG" \
                    rollout status deployment/college-frontend --timeout=180s

                    NODE_IP=$(hostname -I | awk '{print $1}')

                    echo "Checking application at ${NODE_IP}:30080"

                    for i in {1..10}; do
                        if curl -fsS "http://${NODE_IP}:30080/api/health"; then
                            echo "Application health check passed"
                            exit 0
                        fi

                        echo "Waiting for application health check... Attempt $i"
                        sleep 5
                    done

                    echo "Application health check failed"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'Kubernetes CI/CD Pipeline completed successfully!'
            sh 'rm -f "$IMAGE_DIR/backend.tar" "$IMAGE_DIR/frontend.tar"'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins Console Output.'
        }
    }
}

