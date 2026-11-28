pipeline {
    agent any

    environment {
        IMAGE = 'ghcr.io/amirtalbi936-dot/my-app'
    }

    stages {

        // 1. Checkout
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

        // 3. Push Docker Image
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

        // 5. Deploy to Kubernetes
        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([
                    file(
                        credentialsId: 'kubeconfig',
                        variable: 'KUBECONFIG'
                    )
                ]) {
                    sh '''
                        kubectl apply -f deployment.yaml
                        kubectl apply -f service.yaml

                        kubectl rollout restart deployment/my-app

                        kubectl rollout status deployment/my-app

                        kubectl get pods
                        kubectl get services
                    '''
                }
            }
        }
    }
}