
pipeline {
    agent any

    options {
        skipStagesAfterUnstable()

        buildDiscarder(logRotator(
            numToKeepStr: '10',
            artifactNumToKeepStr: '5'
        ))
    }

    tools {
        nodejs 'NodeJS22'
    }

    environment {
        APP_NAME = 'devops-cicd-demo'
    }

    stages {

        stage('Verify Environment') {
            steps {
                echo "Application: ${APP_NAME}"
                echo "Branch: ${env.BRANCH_NAME}"
                echo "Build Number: ${BUILD_NUMBER}"

                sh 'node --version'
                sh 'npm --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Test') {
            steps {
                sh 'rm -f reports/junit.xml'

                catchError(
                    buildResult: 'UNSTABLE',
                    stageResult: 'UNSTABLE',
                    catchInterruptions: false
                ) {
                    sh 'npm test'
                }
            }

            post {
                always {
                    junit 'reports/junit.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh '''
                    rm -rf artifacts
                    mkdir -p artifacts

                    tar -czf artifacts/${APP_NAME}-${BUILD_NUMBER}.tar.gz \
                        app.js package.json package-lock.json

                    ls -lh artifacts/
                '''
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts(
                    artifacts: 'artifacts/*.tar.gz',
                    fingerprint: true,
                    onlyIfSuccessful: true
                )
            }
        }

        stage('Deploy to Staging') {
            when {
                branch 'develop'
            }

            steps {
                echo 'Deploying to STAGING environment'
                echo 'Staging deployment successful (simulation)'
            }
        }

        stage('Production Approval') {
            when {
                branch 'main'
            }

            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input(
                        message: 'Approve production deployment?',
                        ok: 'Approve Deployment'
                    )
                }

                echo 'Production deployment approved'
            }
        }

        stage('Deploy to Production') {
            when {
                branch 'main'
            }

            steps {
                echo 'Deploying to PRODUCTION environment'
                echo 'Production deployment successful (simulation)'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution finished'
        }

        success {
            echo 'CI pipeline completed successfully'
        }

        unstable {
            echo 'CI pipeline is unstable'
        }

        failure {
            echo 'CI pipeline failed'
        }

        aborted {
            echo 'Pipeline aborted. Deployment cancelled.'
        }
    }
}
