pipeline {
    agent any

    environment {
        APP_DIR = '/opt/python-app'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -r requirements.txt
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    python3 -m py_compile app.py
                    echo "Python syntax test passed"
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    echo "Starting deployment..."

                    cp app.py requirements.txt /opt/python-app/

                    cd /opt/python-app

                    python3 -m venv venv

                    ./venv/bin/pip install -r requirements.txt

                    sudo systemctl daemon-reload

                    sudo systemctl enable python-app

                    sudo systemctl restart python-app

                    echo "Deployment completed successfully"
                '''
            }
        }
    }
}
