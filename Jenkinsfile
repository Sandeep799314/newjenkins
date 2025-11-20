pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { git 'https://example.com/repo.git' }
        }
        stage('Install') {
            steps { sh 'pip install -r requirements.txt' }
        }
        stage('Migrate') {
            steps { sh 'python manage.py migrate' }
        }
        stage('Test') {
            steps { sh 'echo "No tests added"' }
        }
        stage('Run') {
            steps { sh 'python manage.py runserver' }
        }
    }
}
