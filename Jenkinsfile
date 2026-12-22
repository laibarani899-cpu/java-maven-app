
pipeline {
    agent any

    stages {
        stage('Build') {
            when {
                expression {
                    env.BUILD_NUMBER.toInteger() % 2 == 0
                }
            }
            steps {
                echo 'building the application...'
            }
        }

        stage('Test') {
            steps {
                echo 'testing the application...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'deploying the application...'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
