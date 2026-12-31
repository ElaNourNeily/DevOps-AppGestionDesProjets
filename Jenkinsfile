pipeline {
    agent any

    tools {
        jdk   'JAVA_HOME'
        maven 'MAVEN_HOME'
    }

    environment {
        COMPOSE_PROJECT_NAME = 'appgestion'
    }

    stages {

        stage('1 - Git') {
            steps {
                checkout scm
            }
        }

        stage('2 - Build') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('3 - Tests') {
            steps {
                dir('backend') {
                    sh 'mvn test'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        stage('4 - Docker Build') {
            steps {
                sh 'docker compose build'
            }
        }

        stage('5 - Docker Deploy') {
            steps {
                sh 'docker compose up -d'
                sh 'docker compose ps'
            }
        }
    }

    post {
        success { echo 'Pipeline OK' }
        failure { echo 'Pipeline FAILED' }
    }
}
