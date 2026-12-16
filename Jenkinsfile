pipeline {
    agent any

    environment {
        SCANNER_HOME = tool 'SonarScanner'
        DOCKER_SERVER = '56.228.34.69'
        REPO_URL = 'https://github.com/70180379-eng/abdullah2004.git'
    }

    stages {
        stage('1. Git Checkout') {
            steps {
                git branch: 'main', url: "${REPO_URL}"
            }
        }

        stage('2. SonarQube Code Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        ${SCANNER_HOME}/bin/sonar-scanner \
                        -Dsonar.projectName=node-todo-app \
                        -Dsonar.projectKey=node-todo-app \
                        -Dsonar.sources=.
                    '''
                }
            }
        }

        stage('3. Deploy to Docker Server') {
            steps {
                sshagent(credentials: ['docker-ssh-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=no ubuntu@${DOCKER_SERVER} "
                            rm -rf abdullah2004 &&
                            git clone ${REPO_URL} &&
                            cd abdullah2004 &&
                            docker build -t node-todo-app . &&
                            docker rm -f todo-container || true &&
                            docker run -d --name todo-container -p 8000:8000 node-todo-app
                        "
                    '''
                }
            }
        }
    }
}
