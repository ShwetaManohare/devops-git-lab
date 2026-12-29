pipeline {
    agent any

    environment {
        TOMCAT_WEBAPPS = '/opt/tomcat/webapps'             // change to your path
        APP_NAME = 'myapp'                                 // change to your app name
        APP_URL  = 'http://localhost:8081/myapp/'          // change port/name
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'dev', url: 'https://github.com/<username>/<repo>.git'
            }
        }
        stage('Build') {
            steps { sh 'mvn clean compile' }
        }
        stage('Test') {
            steps { sh 'mvn test' }
        }
        stage('Package') {
            steps { sh 'mvn package' }
        }
        stage('Archive') {
            steps { archiveArtifacts artifacts: 'target/*.war', fingerprint: true }
        }
        stage('Deploy') {
            steps {
                sh '''
                    rm -rf "$TOMCAT_WEBAPPS/$APP_NAME" "$TOMCAT_WEBAPPS/$APP_NAME.war"
                    cp target/*.war "$TOMCAT_WEBAPPS/$APP_NAME.war"
                '''
            }
        }
        stage('Verify') {
            steps {
                sh '''
                    for i in $(seq 1 12); do
                        code=$(curl -s -o /dev/null -w "%{http_code}" "$APP_URL" || true)
                        [ "$code" = "200" ] && echo "App is up" && exit 0
                        sleep 5
                    done
                    echo "Failed, last status: $code"
                    exit 1
                '''
            }
        }
    }
}