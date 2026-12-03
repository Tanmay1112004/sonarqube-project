
pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Tanmay1112004/sonarqube-project'
            }
        }

        stage('Check Environment') {
            steps {
                sh '''
                    python3 --version
                    git --version
                    /opt/sonar-scanner/bin/sonar-scanner --version
                '''
            }
        }

        stage('Create Virtual Environment') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/python -m pip install --upgrade pip
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    .venv/bin/python -m pip install -r requirements.txt
                    .venv/bin/python -m pip install pytest pytest-cov
                '''
            }
        }

        stage('Run Tests and Coverage') {
            steps {
                sh '''
                    .venv/bin/python -m pytest \
                        --cov=app \
                        --cov-report=xml \
                        -v

                    test -f coverage.xml
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('MySonar') {
                    withCredentials([
                        string(
                            credentialsId: 'sonar-token',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {
                        sh '''
                            /opt/sonar-scanner/bin/sonar-scanner \
                              -Dsonar.projectKey=sonarqube-basic-project \
                              -Dsonar.projectName="Python Basic Project" \
                              -Dsonar.sources=. \
                              -Dsonar.python.coverage.reportPaths=coverage.xml \
                              -Dsonar.sourceEncoding=UTF-8 \
                              -Dsonar.exclusions=".venv/**,**/__pycache__/**,**/.pytest_cache/**"
                        '''
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    script {
                        def qualityGate = waitForQualityGate()

                        if (qualityGate.status != 'OK') {
                            error "Quality Gate failed: ${qualityGate.status}"
                        }

                        echo 'SonarQube Quality Gate: PASSED'
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed.'
        }

        success {
            echo 'CI pipeline successful!'
        }

        failure {
            echo 'CI pipeline failed. Check Console Output.'
        }
    }
}
