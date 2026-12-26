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

        stage('Docker Image Build') {
            steps {
                script {
                    def gitSha = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()

                    def imageTag = "${env.BUILD_NUMBER}-${gitSha}"

                    echo "Building Docker images with tag: ${imageTag}"

                    withEnv(["IMAGE_TAG=${imageTag}"]) {
                        sh '''
                            set -eu

                            docker build \
                                -t retail-catalog:${IMAGE_TAG} \
                                -f src/catalog/Dockerfile \
                                src/catalog

                            docker build \
                                -t retail-cart:${IMAGE_TAG} \
                                -f src/cart/Dockerfile \
                                src/cart

                            docker build \
                                -t retail-orders:${IMAGE_TAG} \
                                -f src/orders/Dockerfile \
                                src/orders

                            docker build \
                                -t retail-checkout:${IMAGE_TAG} \
                                -f src/checkout/Dockerfile \
                                .

                            docker build \
                                -t retail-ui:${IMAGE_TAG} \
                                -f src/ui/Dockerfile \
                                .
                        '''
                    }
                }
            }
        }

        stage('Trivy Vulnerability Scan') {
            steps {
                script {
                    def gitSha = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()

                    def imageTag = "${env.BUILD_NUMBER}-${gitSha}"

                    echo "Scanning Docker images with tag: ${imageTag}"

                    withEnv(["IMAGE_TAG=${imageTag}"]) {
                        sh '''
                            set -eu

                            mkdir -p reports/trivy

                            trivy --config "" --timeout 30m image \
                                --ignorefile "" \
                                --scanners vuln \
                                --severity HIGH,CRITICAL \
                                --exit-code 0 \
                                --format json \
                                --output reports/trivy/catalog.json \
                                retail-catalog:${IMAGE_TAG}

                            trivy --config "" --timeout 30m image \
                                --ignorefile "" \
                                --scanners vuln \
                                --severity HIGH,CRITICAL \
                                --exit-code 0 \
                                --format json \
                                --output reports/trivy/cart.json \
                                retail-cart:${IMAGE_TAG}

                            trivy --config "" --timeout 30m image \
                                --ignorefile "" \
                                --scanners vuln \
                                --severity HIGH,CRITICAL \
                                --exit-code 0 \
                                --format json \
                                --output reports/trivy/orders.json \
                                retail-orders:${IMAGE_TAG}

                            trivy --config "" --timeout 30m image \
                                --ignorefile "" \
                                --scanners vuln \
                                --severity HIGH,CRITICAL \
                                --exit-code 0 \
                                --format json \
                                --output reports/trivy/checkout.json \
                                retail-checkout:${IMAGE_TAG}

                            trivy --config "" --timeout 30m image \
                                --ignorefile "" \
                                --scanners vuln \
                                --severity HIGH,CRITICAL \
                                --exit-code 0 \
                                --format json \
                                --output reports/trivy/ui.json \
                                retail-ui:${IMAGE_TAG}
                        '''
                    }
                }

                archiveArtifacts(
                    artifacts: 'reports/trivy/*.json',
                    fingerprint: true,
                    allowEmptyArchive: false
                )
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