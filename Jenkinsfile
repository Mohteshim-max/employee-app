pipeline {
    agent any

    stages {

        stage('Build Image') {
            steps {
                sh 'docker build -t employee-app .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker stop employee-app || true
                docker rm employee-app || true

                docker run -d \
                --name employee-app \
                -p 5000:5000 \
                employee-app
                '''
            }
        }
    }
}
