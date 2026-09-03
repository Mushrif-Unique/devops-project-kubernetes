pipeline {

    agent any

    environment {
        IMAGE_NAME = "nawasmushrif/devops-project3"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Project 3 source code...'
                checkout scm
            }
        }

        stage('Environment Check') {
            steps {
                sh 'git --version'
                sh 'docker --version'
                sh 'docker ps'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t $IMAGE_NAME:$BUILD_NUMBER ./app
                '''
            }
        }

        stage('Docker Image Check') {
            steps {
                sh '''
                    docker images | grep devops-project3
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin

                        docker push $IMAGE_NAME:$BUILD_NUMBER

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            agent {
                label 'windows-k8s'
            }

            steps {

                echo 'Deploying application to Kubernetes...'

                checkout scm

                bat '''
                    kubectl apply -f k8s\\namespace.yaml
                    kubectl apply -f k8s\\configmap.yaml
                    kubectl apply -f k8s\\secret.yaml
                    kubectl apply -f k8s\\deployment.yaml
                    kubectl apply -f k8s\\service.yaml
                '''

                bat '''
                    kubectl set image deployment/devops-dashboard devops-dashboard=%IMAGE_NAME%:%BUILD_NUMBER% -n project3
                '''
            }
        }

        stage('Verify Kubernetes Deployment') {
            agent {
                label 'windows-k8s'
            }

            steps {

                echo 'Verifying Kubernetes deployment...'

                bat '''
                    kubectl rollout status deployment/devops-dashboard -n project3 --timeout=120s
                '''

                bat '''
                    kubectl get deployment -n project3
                    kubectl get pods -n project3
                    kubectl get services -n project3
                '''
            }
        }
    }

    post {
        success {
            echo 'Project 3 CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'Project 3 CI/CD pipeline failed.'
        }
    }
}