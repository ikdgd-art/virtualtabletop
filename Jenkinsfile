pipeline {
  agent any
  triggers { pollSCM('* * * * *') }
  environment {
    KUBECONFIG    = '/home/ubuntu/.kube/config'
    MINIKUBE_HOME = '/home/ubuntu'
  }
  stages {
    stage('Build image') {
      steps {
        sh 'echo Prueba Parte 4 Jenkinsfile desde Git'
        sh 'docker compose build'
      }
    }
    stage('Redeploy with Docker') {
      steps {
        sh 'docker compose down'
        sh 'docker compose up -d --wait'
        sh 'curl -fsS -o /dev/null http://localhost:8272/fonts.css'
      }
    }
    stage('Deploy to Kubernetes') {
      steps {
        sh 'docker tag virtualtabletop:latest virtualtabletop:${BUILD_NUMBER}'
        sh 'minikube image load virtualtabletop:${BUILD_NUMBER}'
        sh 'sed "s/IMAGE_TAG/${BUILD_NUMBER}/" k8s/deployment.yaml | kubectl apply -f -'
        sh 'kubectl apply -f k8s/service.yaml'
        sh 'kubectl rollout status deployment/vtt --timeout=120s'
        sh 'docker image prune -f || true'
      }
    }
  }
}
