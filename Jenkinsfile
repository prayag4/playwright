pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Code checked out from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Preparing Playwright execution'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Playwright tests'
            }
        }

        stage('Report') {
            steps {
                echo 'Generating test report'
            }
        }
    }
}