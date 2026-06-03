pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building WAR application...'
                sh 'mvn clean package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        mvn sonar:sonar \
                        -Dsonar.projectKey=jenk-ci-cd
                    '''
                }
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
    }
}
