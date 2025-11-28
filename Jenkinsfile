pipeline {
  agent any

  environment {
    // example env var available in all stages
    APP_ENV = "${env.BRANCH_NAME == 'main' ? 'production' : 'feature'}"
  }

  stages {
    stage('Info') {
      steps {
        echo "Running pipeline for branch: ${env.BRANCH_NAME}"
        echo "APP_ENV = ${env.APP_ENV}"
      }
    }

    stage('Build') {
      steps {
        echo "Simulating build..."
        // replace with actual build commands, e.g., mvn package or npm ci
        sh 'sleep 1'
      }
    }

    stage('Tests') {
      steps {
        script {
          if (env.BRANCH_NAME == 'main') {
            echo "Main branch — running FULL tests"
            sh 'sleep 2'
            // e.g., sh 'pytest tests'
          } else {
            echo "Feature branch — running QUICK tests"
            sh 'sleep 1'
            // e.g., sh 'pytest tests/unit'
          }
        }
      }
    }

    stage('Post') {
      steps {
        echo "Done for ${env.BRANCH_NAME}"
      }
    }
  }

  post {
    success {
      echo "Pipeline SUCCESS on ${env.BRANCH_NAME}"
    }
    failure {
      echo "Pipeline FAILURE on ${env.BRANCH_NAME}"
    }
  }
}
