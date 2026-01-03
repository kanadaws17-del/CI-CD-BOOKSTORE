pipeline {
  agent any
  tools { jdk 'JDK-17'; maven 'Maven-3.9.6' }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Build & Test') {
      steps { sh 'mvn -B clean test' }
      post { always { junit '**/target/surefire-reports/*.xml' } }
    }
    stage('Package') {
      steps {
        sh 'mvn -B -DskipTests package'
        archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
      }
    }
  }
  post {
    success { echo 'Build succeeded.' }
    failure { echo 'Build failed — check logs.' }
  }
}
