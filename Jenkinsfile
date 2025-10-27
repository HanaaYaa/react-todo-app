pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                echo 'Cloning source code...'
                git branch: 'main', url: 'https://github.com/HanaaYaa/react-todo-app.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing npm packages...'
                sh 'npm install'
            }
        }

        stage('Build Application') {
            steps {
                echo 'Building the React app...'
                sh 'npm run build'
            }
        }

        stage('Deploy with PM2') {
            steps {
                echo 'Deploying app with PM2...'
                sh '''
                npm install -g pm2
                pm2 start npm --name "react-todo-app" -- start
                '''
            }
        }
    }

    post {
        success {
            echo 'Build and deployment successful!'
        }
        failure {
            echo 'Build failed. Please check the logs.'
        }
    }
}
