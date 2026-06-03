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

        stage('Deploy to Tomcat') {
            steps {
                deploy adapters: [
                    tomcat9(
                        credentialsId: 'tomcat',
                        path: '',
                        url: 'http://13.200.222.143:8080'
                    )
                ],
                contextPath: 'sonar-qube-war-example',
                war: 'target/*.war'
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
