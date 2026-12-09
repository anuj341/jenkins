
pipeline {
    agent any

    stages {
        stage('Hello World') {
            steps {
                echo 'Hello World!'
                echo 'Jenkins Pipeline is working successfully!'
            }
        }

        stage('Check Linux') {
            steps {
                sh 'whoami'
                sh 'hostname'
                sh 'pwd'
            }
        }

        stage('Git Check') {
            steps {
                sh 'git --version'
            }
        }
    }
}
