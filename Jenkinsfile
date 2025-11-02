pipeline {
  agent { docker { image 'node:18-alpine' } }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Install')  { steps { sh 'npm ci || npm i' } }
    stage('Test')     { steps { sh 'npm test' } }
    stage('Build')    { steps { sh 'npm run build' } }
    stage('Archive')  { steps { archiveArtifacts artifacts: 'dist/**', fingerprint: true } }
  }
}
