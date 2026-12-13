pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Pulling code from GitHub repository...'
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'Compiling HW.java...'
                sh 'javac HW.java'
            }
        }
        stage('Test') {
            steps {
                echo 'Running HW program test...'
                sh 'java HW'
            }
        }
        stage('Notify') {
            steps {
                echo "SUCCESS: Pipeline build #${BUILD_NUMBER} completed all stages!"
            }
        }
    }
}
