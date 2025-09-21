pipeline {
  agent any
  stages {
    stage('Checkout') { steps { echo 'Checking out...' } }
    stage('Build') { steps { bat 'echo Building > build.log' } }
    stage('Test')  { steps { bat 'echo Testing > test.log' } }
  }
  post { always { archiveArtifacts artifacts: '*.log' } }
}