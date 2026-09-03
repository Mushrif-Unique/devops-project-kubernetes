pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'nawasmushrif/devops-project3'
    }

    stages {

        stage('Checkout') {
            steps {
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
                    docker build \
                      -t ${DOCKER_IMAGE}:${BUILD_NUMBER} \
                      ./app
                '''
            }
        }

        stage('Docker Image Check') {
            steps {
                sh 'docker images | grep devops-project3'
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
                        echo "$DOCKER_PASSWORD" | docker login \
                          -u "$DOCKER_USERNAME" \
                          --password-stdin

                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}

                        docker logout
                    '''
                }
            }
        }

        stage('Kubernetes Connection Test') {
            agent {
                label 'windows-k8s'
            }

            steps {
                bat 'kubectl cluster-info'
                bat 'kubectl get nodes'
                bat 'kubectl get pods -n project3'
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