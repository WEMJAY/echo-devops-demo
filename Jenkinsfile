pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        echo '===== Starting Jenkins Pipeline ====='
        sh 'chmod +x build.sh || true'
        sh './build.sh'
        echo '===== Pipeline Finished Successfully ====='
      }
    }
  }
}
