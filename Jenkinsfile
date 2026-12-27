
pipeline {
    agent {
        kubernetes {
            cloud 'minikube'
            namespace 'jenkins'
            defaultContainer 'playwright-shard-1'

            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: playwright-shard-1
      image: mcr.microsoft.com/playwright:v1.54.2-noble
      command: ["cat"]
      tty: true

    - name: playwright-shard-2
      image: mcr.microsoft.com/playwright:v1.54.2-noble
      command: ["cat"]
      tty: true
'''
        }
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    options {
        timestamps()
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                container('playwright-shard-1') {
                    sh 'npm ci'
                }
            }
        }

        stage('Run Playwright Tests') {
            parallel {

                stage('Shard 1') {
                    steps {
                        container('playwright-shard-1') {
                            withEnv([
                                'CI=true',
                                'PW_BLOB_OUTPUT_DIR=all-blob-reports/shard-1'
                            ]) {
                                sh '''
                                    npx playwright test \
                                    test.spec.js example.spec.js \
                                    --project=chromium \
                                    --shard=1/2 \
                                    --output=test-results/shard-1
                                '''
                            }
                        }
                    }
                }

                stage('Shard 2') {
                    steps {
                        container('playwright-shard-2') {
                            withEnv([
                                'CI=true',
                                'PW_BLOB_OUTPUT_DIR=all-blob-reports/shard-2'
                            ]) {
                                sh '''
                                    npx playwright test \
                                    test.spec.js example.spec.js \
                                    --project=chromium \
                                    --shard=2/2 \
                                    --output=test-results/shard-2
                                '''
                            }
                        }
                    }
                }
            }
        }

        stage('Merge Reports') {
            steps {
                container('playwright-shard-1') {
                    sh '''
                        mkdir -p all-blob-reports-merge

                        for dir in all-blob-reports/shard-*; do
                            for file in "$dir"/*.zip; do
                                [ -f "$file" ] || continue
                                cp "$file" \
                                "all-blob-reports-merge/$(basename "$dir")-$(basename "$file")"
                            done
                        done

                        npx playwright merge-reports \
                        --reporter html \
                        all-blob-reports-merge
                    '''
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'playwright-report/**,test-results/**',
                             allowEmptyArchive: true
        }
    }
}
