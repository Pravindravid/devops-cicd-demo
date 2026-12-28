
pipeline {
    agent any

    parameters {
        string(
            name: 'APP_VERSION',
            defaultValue: '1.0.0',
            description: 'Enter application version'
        )

        choice(
            name: 'DEPLOY_ENV',
            choices: ['development', 'staging', 'production'],
            description: 'Select deployment environment'
        )

        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Run application tests'
        )

        booleanParam(
            name: 'DEPLOY',
            defaultValue: false,
            description: 'Enable deployment'
        )
    }

    environment {
        APP_NAME = 'devops-cicd-demo'
    }

    stages {
        stage('Configuration') {
            steps {
                echo "Application: ${env.APP_NAME}"
                echo "Version: ${params.APP_VERSION}"
                echo "Environment: ${params.DEPLOY_ENV}"
                echo "Run Tests: ${params.RUN_TESTS}"
                echo "Deploy: ${params.DEPLOY}"
            }
        }

        stage('Build') {
            steps {
                echo "Building ${env.APP_NAME}"
                echo "Version: ${params.APP_VERSION}"
            }
        }

        stage('Test') {
            when {
                expression {
                    return params.RUN_TESTS
                }
            }

            steps {
                echo 'Running application tests'
            }
        }

        stage('Deploy') {
            when {
                expression {
                    return params.DEPLOY
                }
            }

            steps {
                echo "Deploying to ${params.DEPLOY_ENV}"
                echo "Version: ${params.APP_VERSION}"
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
