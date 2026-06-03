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

        /*
        stage('Quality Gate') {
            steps {
                timeout(time: 2, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        */

        stage('Verify Artifact') {
            steps {
                sh 'ls -lh target/*.war'
            }
        }

        stage('Upload to JFrog') {
            steps {
                rtUpload(
                    serverId: 'Jfrog',
                    spec: '''
                    {
                      "files": [
                        {
                          "pattern": "target/*.war",
                          "target": "sk/"
                        }
                      ]
                    }
                    '''
                )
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
