pipeline {
    agent any

    tools {
        nodejs 'NodeJS'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build') {
            environment {
                NODE_OPTIONS = '--openssl-legacy-provider'
                CI = 'false'
            }
            steps {
                sh 'npm run build'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv(
                        installationName: 'SonarQube'
                    ) {
                        withCredentials([
                            string(
                                credentialsId: 'sonarqube-token-new',
                                variable: 'SONAR_TOKEN'
                            )
                        ]) {
                            sh '''
                                if [ -z "$SONAR_TOKEN" ]; then
                                    echo "ERROR: SONAR_TOKEN is empty"
                                    exit 1
                                fi

                                echo "SONAR_TOKEN is present"
                                echo "Checking SonarQube token..."

                                curl -sS -u "$SONAR_TOKEN:" \
                                "$SONAR_HOST_URL/api/authentication/validate"

                                echo
                            '''

                            sh "${scannerHome}/bin/sonar-scanner"
                        }
                    }
                }
            }
        }
    }
}