pipeline {
 agent any
 environment {
 VENV = 'venv'
 SONARQUBE_SERVER = 'MySonar'
 }
 stages {
 stage('Checkout') {
 steps { git branch: 'main', url: 'https://github.com/Bodeayman/microblog.git' }
 }
 stage('Setup Python') {
 steps {
 sh '''
 python3 -m venv ${VENV}
 . ${VENV}/bin/activate
 pip install --upgrade pip
 pip install -r requirements.txt
 '''
 }
 }
 stage('Static analysis') {
 steps {
 sh '''
 . ${VENV}/bin/activate
 pip install pylint bandit || true
 pylint app --exit-zero || true
 bandit -r app -f json -o bandit-report.json || true
 '''
 }
 post { always { archiveArtifacts 'bandit-report.json' } }
 }
 stage('Unit tests') {
 steps {
 sh '''
 . ${VENV}/bin/activate
 pip install pytest pytest-cov || true
 pytest --cov=app --cov-report=xml || true
 '''
 }
 post { always { archiveArtifacts 'coverage.xml' } }
 }
 stage('SonarQube analysis') {
 steps {
 withSonarQubeEnv("${SONARQUBE_SERVER}") {
 sh 'sonar-scanner'
 }
 }
 }
 stage('Quality Gate') {
 steps {
 timeout(time: 2, unit: 'MINUTES') {
 waitForQualityGate abortPipeline: true
 }
 }
 }
 stage('Deploy (Demo)') {
 steps {
 sh '''
 docker build -t microblog-app .
 docker run -d -p 5000:5000 --name microblog microblog-app || true
 '''
 }
 }
 }
 post {
 success { slackSend channel: '#jenkins-notify', message: "SUCCESS: Job ${env.JOB_NAME}" }
 failure { slackSend channel: '#jenkins-notify', message: "FAILED: Job ${env.JOB_NAME}" }
 }
}
