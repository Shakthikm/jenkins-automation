
pipeline {
    agent any

    environment {
        APP_HOST = 'ubuntu@YOUR_APPLICATION_EC2_PUBLIC_IP'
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
                sshagent(credentials: ['deploy-ssh-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=accept-new $APP_HOST \
                        "mkdir -p $APP_DIR"

                        scp -o StrictHostKeyChecking=accept-new \
                        app.py requirements.txt \
                        $APP_HOST:$APP_DIR/

                        ssh -o StrictHostKeyChecking=accept-new $APP_HOST \
                        "cd $APP_DIR &&
                         python3 -m venv venv &&
                         ./venv/bin/pip install -r requirements.txt &&
                         sudo /usr/bin/systemctl daemon-reload &&
                         sudo /usr/bin/systemctl enable python-app &&
                         sudo /usr/bin/systemctl restart python-app"
                    '''
                }
            }
        }
    }
}

pipeline {
    agent any

    environment {
        APP_HOST = 'ubuntu@YOUR_APPLICATION_EC2_PUBLIC_IP'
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
                sshagent(credentials: ['deploy-ssh-key']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=accept-new $APP_HOST \
                        "mkdir -p $APP_DIR"

                        scp -o StrictHostKeyChecking=accept-new \
                        app.py requirements.txt \
                        $APP_HOST:$APP_DIR/

                        ssh -o StrictHostKeyChecking=accept-new $APP_HOST \
                        "cd $APP_DIR &&
                         python3 -m venv venv &&
                         ./venv/bin/pip install -r requirements.txt &&
                         sudo /usr/bin/systemctl daemon-reload &&
                         sudo /usr/bin/systemctl enable python-app &&
                         sudo /usr/bin/systemctl restart python-app"
                    '''
                }
            }
        }
    }
}

