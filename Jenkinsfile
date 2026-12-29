
pipeline {
    agent any

    tools {
        nodejs 'NodeJS22'
    }

    environment {
        APP_NAME = 'devops-cicd-demo'
    }

    stages {
        stage('Verify Environment') {
            steps {
                echo "Application: ${env.APP_NAME}"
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
                sh 'npm test'
            }
        }

        stage('Package') {
            steps {
                sh '''
                    mkdir -p artifacts
                    tar -czf artifacts/app-${BUILD_NUMBER}.tar.gz \
                        app.js package.json package-lock.json
                '''
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'artifacts/*.tar.gz',
                                 fingerprint: true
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

        failure {
            echo 'CI pipeline failed'
        }
    }
}
