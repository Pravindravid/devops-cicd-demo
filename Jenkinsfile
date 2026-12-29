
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

        stage('Deploy') {
            steps {
                echo 'Quality gate passed'
                echo 'Application ready for deployment'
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
    }
}
