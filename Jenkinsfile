pipeline {
    agent any
    stages {
        stage('SCM Checkout') {
            steps {
                retry(3) {
                    git branch: 'main', url: 'https://github.com/Ishan-Avishka/GitHub-Docker-and-Jenkins-CI-CD-Pipeline.git'
                }
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ishandesilva/nodeapp-cuban:${BUILD_NUMBER} .'
            }
        }
        stage('Login to Docker Hub') {
            steps {
                withCredentials([string(credentialsId: 'test-dockerhubpassword', variable: 'dockerhubpass')]) {
                    sh "docker login -u ishandesilva -p ${dockerhubpass}"
                }
            }
        }
        stage('Push Image') {
            steps {
                sh 'docker push ishandesilva/nodeapp-cuban:${BUILD_NUMBER}'
            }
        }
    }
    post {
        always {
            sh 'docker logout'
        }
    }
}