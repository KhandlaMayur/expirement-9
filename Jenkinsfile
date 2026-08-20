pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub...'
                checkout scm
            }
        }

        stage('Check HTML File') {
            steps {
                echo 'Checking index.html...'
                bat 'if exist index.html (echo index.html found) else (exit /b 1)'
            }
        }

        stage('Build Success') {
            steps {
                echo 'HTML project checked successfully!'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Jenkins CI Pipeline completed successfully!'
        }

        failure {
            echo 'FAILURE: Jenkins CI Pipeline failed!'
        }
    }
}
