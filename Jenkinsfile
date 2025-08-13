pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Verify & List') {
      steps {
        sh 'test -f index.html && echo "index.html found" || (echo "index.html missing" && exit 1)'
        sh 'ls -lah'
      }
    }
    stage('Archive') {
      steps { archiveArtifacts artifacts: 'index.html', fingerprint: true }
    }
  }
}
