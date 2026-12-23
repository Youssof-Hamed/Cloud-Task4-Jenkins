
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Clone Repository') {
            steps {
                echo 'Cloning GitHub Repository...'
                checkout scm
            }
        }

        stage('Build Project') {
            steps {
                echo 'Building Python Project...'

                bat 'python -m compileall -q calculator.py test_calculator.py'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Dependencies...'

                bat 'python -m pip install -r requirements.txt'
            }
        }

        stage('Run Unit Tests') {
            steps {
                echo 'Running Unit Tests...'

                bat 'python -m pytest -v'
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
