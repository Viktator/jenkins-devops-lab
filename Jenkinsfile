pipeline {
  agent any

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Build') {
      steps {
        writeFile file: 'Dockerfile', text: '''
FROM alpine
CMD ["sh","-c","echo Hello from Jenkins + GitHub"]
'''
        sh 'docker build -t gh-jenkins-demo:${BUILD_NUMBER} .'
      }
    }

    stage('Run') {
      steps {
        sh 'docker run --rm gh-jenkins-demo:${BUILD_NUMBER}'
      }
    }
  }

  post {
    always {
      sh 'docker rmi -f gh-jenkins-demo:${BUILD_NUMBER} || true'
    }
  }
}
