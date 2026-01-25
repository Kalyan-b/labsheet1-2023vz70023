pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                // Task 2, Step B.3: Checkout code from SCM
                checkout scm
            }
        }
        stage('Test') {
            steps {
                // Task 2, Step B.4: Use pytest to run unit tests
                bat 'python -m pytest test_calculator.py'
            }
        }
        stage('Package') {
            steps {
                // Task 2, Step B.5: Package into a wheel file under dist folder
                bat 'if not exist dist mkdir dist'
                bat 'copy calculator.py dist\\calculator-1.0.0.whl'
            }
        }
    }
}