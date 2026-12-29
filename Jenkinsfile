pipeline {
    agent any

  environment {
    PATH = "C:\\maven\\apache-maven-3.10.2-bin\\apache-maven-3.10.2\\bin;${env.PATH}"
    TOMCAT_WEBAPPS = 'C:\\tomcat\\webapps'
    APP_NAME = 'myapp'
    APP_URL  = 'http://localhost:8080/myapp/'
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
                bat 'copy /B /Y target\\*.war "%TOMCAT_WEBAPPS%\\%APP_NAME%.war"'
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