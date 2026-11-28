pipeline {
    agent any

    environment {
        IMAGE = 'ghcr.io/amirtalbi936-dot/my-app'
    }

    stages {

        // 1. Clone project from GitHub
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        // 2. Build Docker Image
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE:latest .'
            }
        }

        // 3. Push Docker Image to GHCR
        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'github-credentials',
                        usernameVariable: 'GITHUB_USER',
                        passwordVariable: 'GITHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$GITHUB_TOKEN" | docker login ghcr.io -u "$GITHUB_USER" --password-stdin
                        docker push $IMAGE:latest
                        docker logout ghcr.io
                    '''
                }
            }
        }

        // 4. Test Kubernetes Connection
        stage('Test Kubernetes Connection') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'kubeconfig',
                        variable: 'KUBECONFIG'
                    )
                ]) {
                    sh '''
                        kubectl get nodes
                        kubectl get pods
                    '''
                }
            }
        }
    }
}