pipeline {
    agent { label 'jenkins-agent' }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-app:latest .'
            }
        }

        stage('Run Container Test') {
            steps {
                sh 'docker run -d -p 5000:5000 --name test-app devops-app:latest'
                sh 'sleep 5'
                sh 'curl -f http://localhost:5000'
                sh 'docker rm -f test-app'
            }
        }

    }
}