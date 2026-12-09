
pipeline {
    agent any

    stages {
        stage('Hello World') {
            steps {
                echo 'Hello World from Jenkins!'
            }
        }

        stage('Check Linux User') {
            steps {
                sh 'whoami'
            }
        }

        stage('Check Hostname') {
            steps {
                sh 'hostname'
            }
        }

        stage('Check Date') {
            steps {
                sh 'date'
            }
        }
    }
}
