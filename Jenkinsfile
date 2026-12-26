
pipeline {
    agent any

    environment {
        NEW_VERSION = '1.3.0'
    }

    stages {
        stage('Build') {
            steps {
                echo "Version: ${NEW_VERSION}"

                withCredentials([
                    usernamePassword(
                        credentialsId: 'Dockerhub-Credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "Docker Hub username: $DOCKER_USER"
                        echo "Docker Hub password: $DOCKER_PASS"
                    '''
                }
            }
        }
    }
}
