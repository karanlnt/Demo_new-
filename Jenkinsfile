pipeline {
  agent any

  environment {
    REGISTRY       = "yourdockerhubuser/flask-login-ci"
    GITHUB_CRED_ID = "github‑creds"
    DOCKER_CRED_ID = "dockerhub‑creds"
  }

  stages {
    stage('Checkout') {
      steps {
        git branch: 'main',
            url: 'https://github.com/yourusername/flask-login-ci.git',
            credentialsId: env.GITHUB_CRED_ID
      }
    }

    stage('Build image') {
      steps {
        script {
          image = docker.build("${REGISTRY}:${env.BUILD_NUMBER}")
        }
      }
    }

    stage('Run tests') {
      steps {
        script {
          image.inside {
            sh 'pytest --maxfail=1 --disable-warnings --junitxml=results.xml'
          }
        }
        junit 'results.xml'
      }
    }

    stage('Push image') {
      when { buildingTag false }
      steps {
        script {
          docker.withRegistry('', env.DOCKER_CRED_ID) {
            image.push("${env.BUILD_NUMBER}")
            image.push('latest')
          }
        }
      }
    }
  }

  post {
    always {
      script {
        sh "docker rmi ${REGISTRY}:${env.BUILD_NUMBER} || true"
      }
    }
  }
}
