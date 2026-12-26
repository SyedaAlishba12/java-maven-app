
pipeline {
    agent any

    environment {
        NEW_VERSION = '1.3.0'
        Dockerhub_Credentials = credentials('Dockerhub-Credentials')
    }

    stages {
        stage('Build') {
            steps {
                echo "Version: ${NEW_VERSION}"

                echo '--- Environment Credentials Method ---'
                sh '''
                    echo "Docker Hub username: $Dockerhub_Credentials_USR"
                    echo "Docker Hub password: $Dockerhub_Credentials_PSW"
                '''

                echo '--- withCredentials Method ---'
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
