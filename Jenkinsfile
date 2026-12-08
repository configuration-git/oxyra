pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Push HTML to Deploy Branch') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'github-token', usernameVariable: 'GIT_USER', passwordVariable: 'GIT_PASS')]) {
                    sh '''
                        git config user.email "jenkins@local.com"
                        git config user.name "Jenkins CI"
                        git checkout -B deploy
                        git add -A
                        git commit -m "Automated HTML deploy #${BUILD_NUMBER}" || true
                        git push https://${GIT_USER}:${GIT_PASS}@github.com/configuration-git/oxyra.git deploy --force
                    '''
                }
            }
        }
    }
}