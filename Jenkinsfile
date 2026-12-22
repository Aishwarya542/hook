pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and test') {
            steps {
                echo 'Checking Python application'
                bat 'C:\\Users\\Aishwarya Y\\AppData\\Local\\Microsoft\\WindowsApps\\python.exe app.py'
            }
        }



        stage('check code verifyability') {
            steps {
               echo 'checking pipeline..'
              bat 'echo " python pipeline executed successfully" '
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully'
        }

        failure {
            echo 'CI Pipeline failed'
        }
    }
}
