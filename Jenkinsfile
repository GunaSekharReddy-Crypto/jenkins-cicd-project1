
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
                echo 'TEST: UPDATED JENKINSFILE FROM GITHUB1'
                checkout scm
                echo 'TEST: UPDATED JENKINSFILE FROM GITHUB2'
            }
        }

        stage('Verify Environment') {
    steps {
        echo 'TEST: UPDATED JENKINSFILE FROM GITHUB3'
        echo 'Checking Jenkins execution environment'

        sh '''
            echo "Current user:"
            whoami

            echo "Current PATH:"
            echo "$PATH"

            echo "Java location:"
            command -v java

            echo "Maven location:"
            command -v mvn

            echo "Java version:"
            java -version

            echo "Maven version:"
            mvn -version
        '''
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
