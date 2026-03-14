pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t python-devops-app .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker rm -f python-container || true'
                sh 'docker run -d -p 5000:5000 --name python-container python-devops-app'
            }
        }

    }
}
