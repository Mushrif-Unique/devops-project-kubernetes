pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Project 3 source code...'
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
                        -t nawasmushrif/devops-project3:${BUILD_NUMBER} \
                        ./app
                '''
            }
        }

        stage('Docker Image Check') {
            steps {
                sh 'docker images | grep devops-project3'
            }
        }
    }

    post {
        success {
            echo 'Project 3 pipeline completed successfully!'
        }

        failure {
            echo 'Project 3 pipeline failed.'
        }
    }
}