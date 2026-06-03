pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building WAR application...'
                sh 'mvn clean package'
            }
        }

        stage('Verify Artifact') {
            steps {
                sh 'ls -lh target/*.war'
            }
        }

    }

    post {
        success {
            archiveArtifacts artifacts: 'target/*.war'
            echo 'WAR archived successfully'
        }

        failure {
            echo 'Build failed'
        }
    }
}
