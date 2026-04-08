pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                bat 'docker build -t myapp .'
            }
        }

        stage('Tag') {
            steps {
                bat 'docker tag myapp myregistrymyappt.azurecr.io/myapp:v1'
            }
        }

        stage('Login ACR') {
            steps {
                bat 'az acr login --name myregistrymyappt'
            }
        }

        stage('Push') {
            steps {
                bat 'docker push myregistrymyappt.azurecr.io/myapp:v1'
            }
        }
    }
}
