
pipeline {
    agent any

    tools {
        jdk 'JDK-21'
        maven 'Maven-3.9.12'
    }

    environment {
        PATH = "/usr/bin:${env.PATH}"
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Starting Retail Store CI pipeline'
                sh 'git log -1 --oneline'
            }
        }

        stage('Java Build and Test') {
            steps {
                sh '''
                    mvn -B -f src/cart/pom.xml clean verify
                    mvn -B -f src/orders/pom.xml clean verify
                    mvn -B -f src/ui/pom.xml clean verify
                '''
            }
        }

        stage('Catalog - Go Build and Test') {
            steps {
                withEnv(['GODEBUG=http2client=0']) {
                    dir('src/catalog') {
                        sh '''
                            go version
                            go test ./...
                            go build ./...
                        '''
                    }
                }
            }
        }

        stage('Checkout - Node.js Build and Test') {
            steps {
                dir('src/checkout') {
                    sh '''
                        node --version
                        corepack yarn --version

                        corepack yarn install --frozen-lockfile --registry https://registry.npmjs.org
                        corepack yarn build
                        corepack yarn test:integration --runInBand
                    '''
                }
            }
        }

                stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner-CLI'

                    withSonarQubeEnv('SonarQube-Local') {
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    script {
                        def qualityGate = waitForQualityGate(
                            abortPipeline: false,
                            webhookSecretId: 'sonarqube-webhook-secret'
                        )

                        echo "SonarQube Quality Gate: ${qualityGate.status}"

                        if (qualityGate.status != 'OK') {
                            currentBuild.result = 'UNSTABLE'
                            echo 'Quality Gate requires review before enforcement.'
                        }
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'All Retail Store CI stages completed successfully.'
        }

        failure {
            echo 'Retail Store CI pipeline failed. Check the stage logs.'
        }

        always {
            echo 'CI pipeline execution completed.'
        }
    }
}
