pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/garrelokesh-lang/portfolio-website.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building project...'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing project...'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                mkdir -p /tmp/website
                cp -r * /tmp/website/
                '''
            }
        }
    }
}