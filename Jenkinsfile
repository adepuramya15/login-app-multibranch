pipeline {
    agent any

    stages {
        stage('Print Branch') {
            steps {
                echo "Building branch: ${env.BRANCH_NAME}"
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t login-app-%BRANCH_NAME% .'
            }
        }
    }

    post {
        success {
            echo "Build successful for branch ${env.BRANCH_NAME}"
        }
        failure {
            echo "Build failed for branch ${env.BRANCH_NAME}"
        }
    }
}
