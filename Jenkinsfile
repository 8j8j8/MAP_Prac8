pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main', url: 'https://github.com/8j8j8/MAP_Prac8.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application...'
                sh 'g++ src/main.cpp -o app'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh './app'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying to server... (simulation)'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully ✅'
        }
        failure {
            echo 'Pipeline failed ❌'
        }
    }
}
