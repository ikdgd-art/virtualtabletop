pipeline {
    agent any

    options { disableConcurrentBuilds() }

    // Check the Git repository every minute for new commits
    triggers { pollSCM('* * * * *') }

    environment { TAG = "${env.BUILD_NUMBER}" }

    stages {
        stage('Clone') {
            steps { checkout scm }
        }
        stage('Build image') {
            steps { sh 'docker compose build' }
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
                sh 'minikube image load virtualtabletop:$TAG'
                sh 'kubectl apply -f k8s/service.yaml'
                sh 'sed "s/IMAGE_TAG/$TAG/" k8s/deployment.yaml | kubectl apply -f -'
                sh 'kubectl rollout status deployment/vtt --timeout=180s'
            }
        }
    }

    post {
        success { echo 'Application deployed correctly' }
        failure { sh 'docker compose logs --tail=50 || true' }
    }
}
