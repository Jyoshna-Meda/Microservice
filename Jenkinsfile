// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v5)
// Command Templates: inline-commands.json (Direct Inline CLI Execution)
// Pipeline: multibranch-test (multibranch_test) | Mode: Multibranch | Branch: checkoutservice
// ============================================================================

pipeline {
  agent any

  tools {
    maven 'maven3'
  }

  options {
    timestamps()
    disableConcurrentBuilds()
    timeout(time: 60, unit: 'MINUTES')
  }

  environment {
    APP_ENV = "non-prod"
    PIPELINE_NAME = "multibranch-test"
    PIPELINE_MODE = "Multibranch"
    TARGET_BRANCH = "checkoutservice"
    SONARQUBE_SERVER = "sonar-server"
    SONAR_TOKEN = credentials('sonarqube-token')
    APP_LANGUAGE = "Java"
    BUILD_TOOL = "Maven"
    RUNTIME_VERSION = "21"
    DEPLOY_ENV = "Dev Integration"
    DOCKER_IMAGE_TAG = "checkoutservice-${BUILD_NUMBER}"
  }

  stages {
    // Branch Stage for "checkoutservice"
    stage('Build') {
      steps {
        // Step: Maven Build (MavenBuild)
        sh 'mvn clean test package'
      }
    }

    // Branch Stage for "checkoutservice"
    stage('Security') {
      steps {
        // Step: SonarQube Scan (SonarQubeScan)
        withSonarQubeEnv('sonar-server') {
          withEnv(["PATH+SONAR=${tool 'SonarScanner'}/bin"]) {
            sh 'sonar-scanner -Dsonar.projectKey=my-service-key -Dsonar.projectName="My Service" -Dsonar.sources=src/'
          }
        }
      }
    }
  }

  post {
    always {
      echo "Completed multibranch-test on branch checkoutservice (Config v5)"
    }
  }
}