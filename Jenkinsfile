
pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    environment {
        APP_NAME = 'devops-cicd-demo'
        APP_VERSION = '1.0.0'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Jenkins Environment') {
            steps {
                echo "Job Name: ${env.JOB_NAME}"
                echo "Build Number: ${env.BUILD_NUMBER}"
                echo "Build ID: ${env.BUILD_ID}"
                echo "Workspace: ${env.WORKSPACE}"
                echo "Build URL: ${env.BUILD_URL}"
                echo "Node Name: ${env.NODE_NAME}"
                echo "Git Commit: ${env.GIT_COMMIT}"
                echo "Git Branch: ${env.GIT_BRANCH}"
            }
        }

        stage('Build') {
            steps {
                echo "Application: ${env.APP_NAME}"
                echo "Version: ${env.APP_VERSION}"

                sh '''
                    echo "Application Name: $APP_NAME"
                    echo "Application Version: $APP_VERSION"
                    echo "Build Number: $BUILD_NUMBER"
                '''
            }
        }

        stage('Test') {
            steps {
                echo "Testing ${env.APP_NAME}"
            }
        }

        stage('Deploy') {
            environment {
                DEPLOY_ENV = 'development'
            }

            steps {
                echo "Deploying ${env.APP_NAME}"
                echo "Environment: ${env.DEPLOY_ENV}"
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution finished'
        }

        success {
            echo 'Pipeline completed successfully'
        }

        failure {
            echo 'Pipeline failed'
        }
    }
}
