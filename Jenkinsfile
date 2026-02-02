pipeline {
    agent any

    tools {
        jdk 'jdk17'          // Name of your JDK installation in Jenkins
        maven 'maven'        // Name of your Maven installation in Jenkins
    }

    environment {
        APP_PORT = '8081'                                  // Port your app runs on
        APP_JAR = 'target/demo-0.0.1-SNAPSHOT.jar'        // Exact JAR name from target folder
    }

    stages {

        stage('Build') {
            steps {
                echo 'Compiling project...'
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Running unit tests...'
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging project...'
                bat 'mvn package'
            }
        }

        stage('Stop Existing App') {
            steps {
                echo "Stopping any existing app on port ${APP_PORT}..."
                bat """
                @echo off
                for /F "tokens=5" %%a in ('netstat -ano ^| findstr :${APP_PORT} ^| findstr LISTENING') do taskkill /F /PID %%a || echo No process found on port ${APP_PORT}
                """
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
                echo "Waiting 10 seconds for app to start..."
                sleep 10
                echo "Checking endpoint..."
                bat "curl http://localhost:${APP_PORT}/hello"
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully! Spring Boot app should be live.'
        }
        failure {
            echo 'Pipeline failed. Check console output for details.'
        }
    }
}
