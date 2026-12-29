
pipeline {
    agent any

    options {
        skipStagesAfterUnstable()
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

        stage('Deploy') {
            steps {
                echo 'Quality gate passed'
                echo 'Deploying application'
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
