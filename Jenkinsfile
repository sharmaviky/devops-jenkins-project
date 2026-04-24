pipeline {
    agent { label 'jenkins-agent' }

    environment {
        IMAGE_NAME = "devops-app"
        TAG = "latest"
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$TAG .'
            }
        }

     stage('Run Container Test') {
    steps {
        sh '''
        docker rm -f test-app || true
        docker run -d -p 5000:5000 --name test-app devops-app:latest
        sleep 5
        docker ps
        docker rm -f test-app
        '''
    }
}

        stage('Docker Hub Login & Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-creds',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {
                    sh '''
                    echo $PASS | docker login -u $USER --password-stdin
                    docker tag $IMAGE_NAME:$TAG $USER/$IMAGE_NAME:$TAG
                    docker push $USER/$IMAGE_NAME:$TAG
                    '''
                }
            }
        }

        stage('Security Scan') {
            steps {
                sh '''
                trivy image devops-app:latest || true
                '''
            }
        }

    }

    post {
        always {
            sh 'docker rm -f test-app || true'
        }

        success {
            echo 'Pipeline executed successfully 🚀'
        }

        failure {
            echo 'Pipeline failed ❌'
        }
    }
}