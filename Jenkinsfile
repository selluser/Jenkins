pipeline {
    agent { label 'docker-agent' }

    environment {
        APP_NAME = 'tp-jenkins'
    }

    stages {
        stage('Info') {
            steps {
                sh 'whoami && hostname && java -version'
            }
        }
        stage('Build') {
            steps {
                sh 'echo "Build de ${APP_NAME} numéro ${BUILD_NUMBER}"'
            }
        }
        stage('Test') {
            steps {
                sh 'echo "tests OK" > result.txt && cat result.txt'
            }
        }
        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'result.txt'
            }
        }
    }

    post {
        success { echo 'Pipeline réussi' }
        failure { echo 'Pipeline en échec' }
    }
}
