// Pipeline script from SCM (Script Path: Jenkinsfile)로 실행합니다.
// Jenkins Credentials에 두 값이 필요합니다.
//   1. Username with password, ID: github-pat  (SCM 체크아웃용)
//   2. Secret file, ID: research-backend-env   (값을 채운 .env 파일)
pipeline {
  agent any

  options {
    disableConcurrentBuilds()
  }

  environment {
    // 배포 화면은 8080, Jenkins는 9090를 사용한다.
    WEB_PORT = '8080'
  }

  stages {
    stage('환경 파일 준비') {
      steps {
        withCredentials([file(credentialsId: 'alfinecdot_thethis_secret_local', variable: 'SECRET_ENV')]) {
          sh 'cp "$SECRET_ENV" .env'
        }
      }
    }

    stage('배포') {
      steps {
        sh 'docker compose up -d --build'
      }
    }

    stage('헬스 체크') {
      steps {
        sh '''
          for i in $(seq 1 60); do
            if curl -fsS "http://host.docker.internal:${WEB_PORT}/" > /dev/null 2>&1; then
              echo "배포 완료: http://localhost:${WEB_PORT}"
              exit 0
            fi
            sleep 5
          done
          echo "헬스 체크 실패"
          exit 1
        '''
      }
    }
  }

  post {
    always {
      sh 'docker compose ps'
    }
  }
}
