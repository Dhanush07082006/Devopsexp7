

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
                bat '"C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" test.py'
            }
        }

        stage('Success') {
            steps {
                echo 'Build Completed Successfully'
            }
        }
    }
}
