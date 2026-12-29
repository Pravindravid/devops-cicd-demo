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
