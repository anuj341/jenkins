
pipeline {
    agent {
        label 'python-worker'
    }

    stages {
        stage('Git Checkout') {
            steps {
                echo 'Code downloaded from GitHub'
            }
        }

        stage('Hello World') {
            steps {
                echo 'Hello World from Jenkins!'
            }
        }

        stage('Worker Information') {
            steps {
                sh 'hostname'
                sh 'whoami'
                sh 'git --version'
            }
        }

        stage('Build Success') {
            steps {
                echo 'GitHub to Jenkins pipeline completed!'
            }
        }
    }
}
