pipeline {
  agent any

  tools {
    jdk 'JDK-21'
    maven 'Maven-3.9.12'
  }
  options {
    timestamps()
    disableConcurrentBuilds()
  }

  stages {
    stage('checkout') {
      steps {
        echo 'Starting Retail Store CI pipeline'
      }
    }
    
    stage('java build and test') {
      steps {
        sh '''
          mvn -B -f src/cart/pom.xml clean verify
          mvn -B -f src/orders/pom.xml clean verify
          mvn -B -f src/ui/pom.xml clean verify
        '''
      }
    }
  }
}


