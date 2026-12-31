
pipeline {
    agent none

    parameters {
        string(
            name: 'SHARD_COUNT',
            defaultValue: '2',
            description: 'Number of Kubernetes Pods / Playwright shards'
        )
    }

    options {
        timestamps()
        skipDefaultCheckout(true)
    }

    stages {
        stage('Checkout Code') {
            agent any

            steps {
                checkout scm

                stash name: 'source-code',
                      includes: '**/*',
                      excludes: '.git/**'
            }
        }

        stage('Run Playwright Tests') {
            steps {
                script {
                    def shardCount = params.SHARD_COUNT.toInteger()

                    if (shardCount < 1 || shardCount > 20) {
                        error('SHARD_COUNT must be between 1 and 20')
                    }

                    def parallelStages = [:]

                    for (int i = 1; i <= shardCount; i++) {
                        def shard = i

                        parallelStages["Shard ${shard}"] = {
                            podTemplate(
                                cloud: 'minikube',
                                namespace: 'jenkins',
                                containers: [
                                    containerTemplate(
                                        name: 'playwright',
                                        image: 'mcr.microsoft.com/playwright:v1.54.2-noble',
                                        command: 'cat',
                                        ttyEnabled: true
                                    )
                                ]
                            ) {
                                node(POD_LABEL) {
                                    container('playwright') {
                                        unstash 'source-code'

                                        withEnv([
                                            'CI=true',
                                            "PW_BLOB_OUTPUT_DIR=all-blob-reports/shard-${shard}"
                                        ]) {
                                            sh """
                                                npm ci

                                                npx playwright test \
                                                    test.spec.js example.spec.js \
                                                    --project=chromium \
                                                    --shard=${shard}/${shardCount} \
                                                    --output=test-results/shard-${shard}
                                            """
                                        }
                                    }

                                    stash name: "shard-${shard}-report",
                                          includes: "all-blob-reports/shard-${shard}/**/*.zip",
                                          allowEmpty: true
                                }
                            }
                        }
                    }

                    parallel parallelStages
                }
            }
        }

        stage('Merge Playwright Reports') {
            agent {
                kubernetes {
                    cloud 'minikube'
                    namespace 'jenkins'

                    yaml '''
                        apiVersion: v1
                        kind: Pod
                        spec:
                        containers:
                            - name: playwright
                            image: mcr.microsoft.com/playwright:v1.54.2-noble
                            command: ["cat"]
                            tty: true
                        '''
                }
            }

            steps {
                container('playwright') {
                    unstash 'source-code'

                    script {
                        def shardCount = params.SHARD_COUNT.toInteger()

                        sh 'mkdir -p all-blob-reports-merge'

                        for (int i = 1; i <= shardCount; i++) {
                            unstash "shard-${i}-report"
                        }

                        sh '''
                            echo "Collecting Blob reports..."

                            find all-blob-reports -type f -name "*.zip" -print || true

                            for dir in all-blob-reports/shard-*; do
                                [ -d "$dir" ] || continue

                                for file in "$dir"/*.zip; do
                                    [ -f "$file" ] || continue
                                    cp "$file" all-blob-reports-merge/
                                done
                            done

                            echo "Collected reports:"
                            ls -lh all-blob-reports-merge/

                            if ls all-blob-reports-merge/*.zip >/dev/null 2>&1; then
                                PLAYWRIGHT_HTML_OUTPUT_DIR=playwright-report \
                                npx playwright merge-reports \
                                    --reporter html \
                                    all-blob-reports-merge
                            else
                                echo "No Blob reports found!"
                                exit 1
                            fi
                        '''
                    }
                }
            }
        }
    }

    post {
        always {
            node('built-in') {
                archiveArtifacts(
                    artifacts: 'playwright-report/**,all-blob-reports-merge/**,test-results/**',
                    allowEmptyArchive: true
                )
            }
        }
    }
}
