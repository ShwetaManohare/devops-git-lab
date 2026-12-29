pipeline {
    agent any

    environment {
        TOMCAT_WEBAPPS = 'C:\\tomcat\\webapps'             // change to your path
        APP_NAME = 'myapp'                                 // change to your app name
        APP_URL  = 'http://localhost:8080/myapp/'          // Tomcat port and app name
    }

    stages {
        stage('Checkout') {
            steps {
                echo '--- Pulling code from Git ---'
                checkout scm
            }
        }
        stage('Build') {
            steps { bat 'mvn -B clean compile' }
        }
        stage('Test') {
            steps { bat 'mvn -B test' }
        }
        stage('Package') {
            steps { bat 'mvn -B package' }
        }
        stage('Archive') {
            steps { archiveArtifacts artifacts: 'target/*.war', fingerprint: true }
        }
        stage('Deploy') {
            steps {
                bat 'copy /Y target\\*.war "%TOMCAT_WEBAPPS%\\%APP_NAME%.war"'
            }
        }
        stage('Verify') {
            steps {
                script {
                    retry(12) {
                        sleep 5
                        def code = bat(returnStdout: true,
                            script: '@curl -s -o NUL -w "%%{http_code}" "%APP_URL%"').trim()
                        if (code != '200') { error "Got HTTP ${code}" }
                    }
                }
            }
        }
    }
}