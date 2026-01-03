pipeline {
  agent any
  tools { jdk 'JDK-17'; maven 'Maven-3.9.6' }
  environment {
    STAGING_HOST = 'staging.example.com'   // TODO: replace with your staging host/IP
    PROD_HOST    = 'prod.example.com'      // TODO: replace with your prod host/IP
    DEPLOY_USER  = 'deployer'              // remote user used for deployment
    SSH_CRED_ID  = 'deploy-ssh-key'        // Jenkins credential ID for SSH key
  }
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

    stage('Deploy to Staging') {
      when { branch 'main' }
      steps {
        sshagent (credentials: [env.SSH_CRED_ID]) {
          sh '''
            set -e
            RELEASE_DIR=/opt/bookstore/releases/${BUILD_NUMBER}
            ssh -o StrictHostKeyChecking=no ${DEPLOY_USER}@${STAGING_HOST} "mkdir -p ${RELEASE_DIR}"
            scp -o StrictHostKeyChecking=no target/*.jar ${DEPLOY_USER}@${STAGING_HOST}:${RELEASE_DIR}/app.jar
            ssh -o StrictHostKeyChecking=no ${DEPLOY_USER}@${STAGING_HOST} "ln -sfn ${RELEASE_DIR} /opt/bookstore/current && sudo systemctl restart bookstore"
          '''
        }
      }
    }

    stage('Health Check (Staging)') {
      when { branch 'main' }
      steps {
        sshagent (credentials: [env.SSH_CRED_ID]) {
          sh 'ssh -o StrictHostKeyChecking=no ${DEPLOY_USER}@${STAGING_HOST} "curl -sSf http://localhost:8080/actuator/health"'
        }
      }
    }

    stage('Promote to Production') {
      when { branch 'main' }
      steps {
        sshagent (credentials: [env.SSH_CRED_ID]) {
          sh '''
            set -e
            RELEASE_DIR=/opt/bookstore/releases/${BUILD_NUMBER}
            ssh -o StrictHostKeyChecking=no ${DEPLOY_USER}@${PROD_HOST} "mkdir -p ${RELEASE_DIR}"
            scp -o StrictHostKeyChecking=no target/*.jar ${DEPLOY_USER}@${PROD_HOST}:${RELEASE_DIR}/app.jar
            ssh -o StrictHostKeyChecking=no ${DEPLOY_USER}@${PROD_HOST} "ln -sfn ${RELEASE_DIR} /opt/bookstore/current && sudo systemctl restart bookstore"
            ssh -o StrictHostKeyChecking=no ${DEPLOY_USER}@${PROD_HOST} "curl -sSf http://localhost:8080/actuator/health"
          '''
        }
      }
    }
  }
  post {
    success { echo 'Build and deployment succeeded.' }
    failure { echo 'Build or deployment failed — check logs.' }
  }
}
