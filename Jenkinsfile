pipeline {
    agent any

    tools {
        jdk 'jdk17'
        maven 'maven'
    }

    environment {
        APP_PORT = '8081'
        APP_JAR = 'target/demo-0.0.1-SNAPSHOT.jar'
    }

    stages {

        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
                bat 'mvn package'
            }
        }

        stage('Stop Existing App') {
            steps {
                echo "Stopping any existing app on port ${APP_PORT}..."
                bat """
                for /f "tokens=5" %%a in ('netstat -ano ^| findstr :${APP_PORT} ^| findstr LISTENING') do taskkill /F /PID %%a
                """
            }
            post {
                failure {
                    echo 'No existing app was running.'
                }
            }
        }

        stage('Run Spring Boot App') {
            steps {
                echo "Starting Spring Boot app..."
                bat "start java -jar ${APP_JAR}"
            }
        }

        stage('Verify App') {
            steps {
                echo 'Waiting 10 seconds for app to start...'
                sleep 10
                echo "Checking endpoint..."
                bat "curl http://localhost:${APP_PORT}/hello"
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully. Spring Boot app is live.'
        }
        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}
