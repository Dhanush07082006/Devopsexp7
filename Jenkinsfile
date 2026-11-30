
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Starting CI Pipeline'
            }
        }

        stage('Run Python') {
            steps {
                bat 'python test.py'
            }
        }

        stage('Success') {
            steps {
                echo 'Build Completed Successfully'
            }
        }
    }
}
