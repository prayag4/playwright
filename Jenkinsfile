pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Repository checked out from GitHub'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t playwright-tests:${BUILD_NUMBER} .'
            }
        }

        stage('Run Playwright Tests') {
            steps {
                sh 'docker run --rm -e CI=true playwright-tests:${BUILD_NUMBER}'
            }
        }
    }
}
