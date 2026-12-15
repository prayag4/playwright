pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Repository checked out from GitHub'
            }
        }
        stage('Clean Previous Reports') {
            steps {
                sh 'rm -rf blob-reports'
                sh 'mkdir -p blob-reports'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t playwright-tests:${BUILD_NUMBER} .'
            }
        }

        stage('Run Playwright Tests') {
            parallel{
                stage('Shard 1'){
                    steps{
                        script{
                            def containerName = "pw-shard-1-${BUILD_NUMBER}"
                            def status = sh(
                                returnStatus : true,
                                script: """
                                docker run --name ${containerName} -e CI=true playwright-tests:${BUILD_NUMBER} \
                                npx playwright test test.spec.js example.spec.js --project=chromium --shard=1/2
                                """
                            )
                            sh 'mkdir -p blob-reports/shard-1'

                            try{
                                sh "docker cp ${containerName}:/app/blob-report/. blob-reports/shard-1/"
                            }
                            finally{
                                sh "docker rm ${containerName} || true"
                            }
                            if(status !=0){
                                unstable('Shard 1 had test failures')
                            }
                        }
                    }
                }
                 stage('Shard 2'){
                    steps{
                        script{
                            def containerName = "pw-shard-2-${BUILD_NUMBER}"
                            def status = sh(
                                returnStatus : true,
                                script: """
                                docker run --name ${containerName} -e CI=true playwright-tests:${BUILD_NUMBER} \
                                npx playwright test test.spec.js example.spec.js --project=chromium --shard=2/2
                                """
                            )
                            sh 'mkdir -p blob-reports/shard-2'

                            try{
                                sh "docker cp ${containerName}:/app/blob-report/. blob-reports/shard-2/"
                            }
                            finally{
                                sh "docker rm ${containerName} || true"
                            }
                            if(status !=0){
                                unstable('Shard 2 had test failures')
                            }
                        }
                    }
                }
            }
        }
    }
}
