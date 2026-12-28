pipeline {
    agent any

    environment {
        APP_NAME = 'devops-cicd-demo'
        API_TOKEN = credentials('demo-api-token')
    }

    stages {
        stage('Configuration') {
            steps {
                echo "Application: ${env.APP_NAME}"
            }
        }

        stage('Verify Credentials') {
            steps {
                sh '''
                    if [ -n "$API_TOKEN" ]; then
                        echo "API token is available"
                    else
                        echo "API token is missing"
                        exit 1
                    fi
                '''
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }

        failure {
            echo 'Pipeline failed'
        }

        always {
            echo 'Pipeline execution finished'
        }
    }
}
