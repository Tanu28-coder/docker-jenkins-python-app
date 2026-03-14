pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git 'https://github.com/Tanu28-coder/docker-jenkins-python-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t python-devops-app .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 5000:5000 python-devops-app'
            }
        }

    }
}










