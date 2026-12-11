pipeline {
    agent any

    environment {
        PYTHONPATH = "access-service:dependency-service:project-service:reports-service:risk-ai"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Unit Tests & Coverage') {
            steps {
                sh '''
                    python3 -m pip install --upgrade pip --break-system-packages || python3 -m pip install --upgrade pip
                    if [ -f access-service/requirements.txt ]; then
                        python3 -m pip install -r access-service/requirements.txt --break-system-packages || python3 -m pip install -r access-service/requirements.txt
                    fi
                    python3 -m pip install pytest pytest-cov fastapi httpx --break-system-packages || python3 -m pip install pytest pytest-cov fastapi httpx
                    python3 -m pytest access-service/tests --cov=access-service --cov-report=term-missing --cov-report=xml:coverage.xml
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    if [ -f access-service/Dockerfile ]; then
                        docker build -t apprm-access-service:jenkins-demo -f access-service/Dockerfile access-service
                    fi
                '''
            }
        }
    }

    post {
        success {
            echo 'Jenkins pipeline succeeded! Ready for PM2 demo.'
        }
        failure {
            echo 'Jenkins pipeline failed; check Console Output for details.'
        }
    }
}
