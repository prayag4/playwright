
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
                sh '''
                    rm -rf blob-reports blob-reports-merge playwright-report
                    mkdir -p blob-reports
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t playwright-tests:${BUILD_NUMBER} .'
            }
        }

        stage('Run Playwright Tests') {
            parallel {
                stage('Shard 1') {
                    steps {
                        script {
                            def containerName = "pw-shard-1-${BUILD_NUMBER}"

                            // Start container and keep it alive
                            sh """
                                docker run -d --name ${containerName} \
                                playwright-tests:${BUILD_NUMBER} \
                                tail -f /dev/null
                            """

                            def status = sh(
                                returnStatus: true,
                                script: """
                                    docker exec -e CI=true ${containerName} \
                                    npx playwright test test.spec.js example.spec.js \
                                    --project=chromium --shard=1/2
                                """
                            )

                            sh 'mkdir -p blob-reports/shard-1'

                            sh """
                                docker cp ${containerName}:/app/blob-report/. \
                                blob-reports/shard-1/
                            """

                            if (status != 0) {
                                unstable('Shard 1 had test failures')
                            }
                        }
                    }
                }

                stage('Shard 2') {
                    steps {
                        script {
                            def containerName = "pw-shard-2-${BUILD_NUMBER}"

                            // Start container and keep it alive
                            sh """
                                docker run -d --name ${containerName} \
                                playwright-tests:${BUILD_NUMBER} \
                                tail -f /dev/null
                            """

                            def status = sh(
                                returnStatus: true,
                                script: """
                                    docker exec -e CI=true ${containerName} \
                                    npx playwright test test.spec.js example.spec.js \
                                    --project=chromium --shard=2/2
                                """
                            )

                            sh 'mkdir -p blob-reports/shard-2'

                            sh """
                                docker cp ${containerName}:/app/blob-report/. \
                                blob-reports/shard-2/
                            """

                            if (status != 0) {
                                unstable('Shard 2 had test failures')
                            }
                        }
                    }
                }
            }
        }


        stage('Merge Playwright Reports') {
            steps {
                script {
                    def mergeContainer = "pw-shard-1-${BUILD_NUMBER}"

                    // Collect ZIP files from both shards
                    sh '''
                        mkdir -p blob-reports-merge

                        find blob-reports -name '*.zip' \
                            -exec cp {} blob-reports-merge/ \\;
                    '''

                    // Verify ZIP files
                    sh '''
                        echo "========== ZIP REPORTS =========="
                        find blob-reports-merge -type f -ls

                        echo "========== CHECK ZIP FILES =========="
                        for file in blob-reports-merge/*.zip; do
                            echo "Checking: $file"
                            unzip -t "$file"
                        done
                    '''

                    // Create destination inside Shard 1
                    sh """
                        docker exec ${mergeContainer} \
                        mkdir -p /app/blob-reports-merge
                    """

                    // Copy both ZIP files into Shard 1
                    sh """
                        docker cp blob-reports-merge/. \
                        ${mergeContainer}:/app/blob-reports-merge/
                    """

                    // Merge reports inside Shard 1
                    sh """
                        docker exec \
                        -e PLAYWRIGHT_HTML_OUTPUT_DIR=/app/playwright-report \
                        -e PLAYWRIGHT_HTML_OPEN=never \
                        ${mergeContainer} \
                        npx playwright merge-reports \
                        --reporter html /app/blob-reports-merge
                    """

                    // Verify generated report
                    sh """
                        docker exec ${mergeContainer} \
                        ls -lah /app/playwright-report
                    """

                    // Copy HTML report to Jenkins workspace
                    sh 'mkdir -p playwright-report'

                    sh """
                        docker cp ${mergeContainer}:/app/playwright-report/. \
                        playwright-report/
                    """

                    sh 'ls -lah playwright-report'
                }
            }
        }

        stage('Archive HTML Report') {
            steps {
                archiveArtifacts artifacts: 'playwright-report/**',
                    allowEmptyArchive: true
            }
        }
    }

    post {
        always {
            sh """
                docker rm -f pw-shard-1-${BUILD_NUMBER} || true
                docker rm -f pw-shard-2-${BUILD_NUMBER} || true
            """
        }
    }
}
