pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/NikiM95/myApp.git'
            }
        }

        stage('Build') {
            steps {
                bat 'echo Running Jenkins pipeline from Jenkinsfile on Windows'
                bat 'dir'
                bat 'type program001.txt'
            }
        }
    }
}
