pipeline {
    agent none

    options {
        skipDefaultCheckout(true)
    }

    environment {
        DOCKER_IMAGE = "nawasmushrif/devops-project3"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            agent any

            steps {
                echo 'Checking out Project 3 source code...'
                checkout scm
            }
        }

        stage('Environment Check') {
            agent any

            steps {
                sh 'git --version'
                sh 'docker --version'
                sh 'docker ps'
            }
        }

        stage('Build Docker Image') {
            agent any

            steps {
                sh """
                    docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} ./app
                """
            }
        }

        stage('Docker Image Check') {
            agent any

            steps {
                sh """
                    docker images | grep devops-project3
                """
            }
        }

        stage('Push to Docker Hub') {
            agent any

            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh """
                        echo \$DOCKER_PASSWORD | docker login -u \$DOCKER_USERNAME --password-stdin
                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                        docker logout
                    """
                }
            }
        }

        stage('Deploy to Kubernetes') {
            agent {
                label 'windows-k8s'
            }

            steps {
                echo 'Deploying application to Kubernetes...'

                bat '''
                    kubectl apply -f k8s\\namespace.yaml
                    kubectl apply -f k8s\\configmap.yaml
                    kubectl apply -f k8s\\secret.yaml
                    kubectl apply -f k8s\\deployment.yaml
                    kubectl apply -f k8s\\service.yaml
                '''

                bat """
                    kubectl set image deployment/devops-dashboard devops-dashboard=${DOCKER_IMAGE}:${IMAGE_TAG} -n project3
                """
            }
        }

        stage('Verify Kubernetes Deployment') {
            agent {
                label 'windows-k8s'
            }

            steps {
                echo 'Verifying Kubernetes deployment...'

                bat '''
                    kubectl rollout status deployment/devops-dashboard -n project3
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