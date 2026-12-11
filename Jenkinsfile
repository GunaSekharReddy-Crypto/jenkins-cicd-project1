
pipeline {

    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
                echo 'Source code downloaded successfully!'
            }
        }

        stage('Verify Environment') {
            steps {
                echo 'Checking Java and Maven versions'

                sh 'java -version'
                sh 'mvn -version'
            }
        }

        stage('Build and Test') {
            steps {
                echo 'Building Java application and running unit tests'

                sh 'mvn -B clean verify'
            }
        }

        stage('Package') {
            steps {
                echo 'Checking generated JAR artifact'

                sh 'ls -lh target/*.jar'
            }
        }
    }

    post {
    always {
        echo 'Publishing test results'

        junit testResults: 'target/surefire-reports/*.xml',
              allowEmptyResults: true
    }

    success {
        archiveArtifacts artifacts: 'target/*.jar',
                         fingerprint: true

        echo 'CI Pipeline completed successfully!'
    }

    failure {
        echo 'CI Pipeline failed. Check the console output.'
    }
}
}
