pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main', url: 'https://github.com/Ashok-thipe/express-frontend.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Restart Express Application') {
            steps {
                sh '''
                pm2 delete express-app || true
                pm2 start server.js --name express-app
                '''
            }
        }

    }
}
