pipeline {
  agent any

  environment {
    IMAGE     = "YOUR_DOCKERHUB_USERNAME/aws-demo-app"
    DOCKERHUB = credentials('dockerhub-creds')
  }

  stages {
    stage('Get Code') {
      steps { checkout scm }
    }
    stage('Test') {
      steps { sh 'python3 -m py_compile app.py' }
    }
    stage('Build Image') {
      steps { sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .' }
    }
    stage('Push Image') {
      steps {
        sh 'echo $DOCKERHUB_PSW | docker login -u $DOCKERHUB_USR --password-stdin'
        sh 'docker push $IMAGE:$BUILD_NUMBER'
        sh 'docker push $IMAGE:latest'
      }
    }
    stage('Deploy') {
      steps {
        sh 'docker rm -f webapp || true'
        sh 'docker run -d --name webapp -p 80:5000 $IMAGE:latest'
      }
    }
  }
}
