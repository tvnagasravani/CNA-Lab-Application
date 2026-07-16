pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo '📥 Checking out source code...'
                checkout scm
            }
        }

        stage('Verify Project Structure') {
            steps {
                script {
                    def requiredFiles = [
                        'client/package.json',
                        'server/package.json',
                        'Dockerfile',
                        'docker-compose.yml'
                    ]

                    requiredFiles.each { file ->
                        if (!fileExists(file)) {
                            error("❌ Missing required file: ${file}")
                        } else {
                            echo "✅ Found: ${file}"
                        }
                    }
                }
            }
        }

        stage('Install Client Dependencies') {
            steps {
                dir('client') {
                    bat 'npm install'
                }
            }
        }

        stage('Build Client') {
            steps {
                dir('client') {
                    bat 'npm run build'
                }
            }
        }

        stage('Install Server Dependencies') {
            steps {
                dir('server') {
                    bat 'npm install'
                }
            }
        }

        stage('Verify Docker') {
            steps {
                bat 'docker --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t rvce-todo-app:latest .'
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline completed successfully.'
        }

        failure {
            echo '❌ Pipeline failed.'
        }
    }
}
