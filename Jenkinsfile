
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

                sh '''
                    node --version
                    npm --version
                    git --version
                    pwd
                '''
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
    }

    post {
        success {
            echo 'CI pipeline completed successfully'
        }

        failure {
            echo 'CI pipeline failed'
        }

        always {
            echo 'Pipeline execution finished'
        }
    }
}
