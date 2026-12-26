pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'building the application...'
            }
        }

        stage('Test') {
            steps {
                echo 'testing the application...'
                error('Simulated test failure')
            }
        }

        stage('Deploy') {
            steps {
                echo 'deploying the application...'
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished'
        }
        success {
            echo 'Pipeline succeeded'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}
