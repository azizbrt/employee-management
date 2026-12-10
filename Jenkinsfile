
pipeline {
    agent any

    environment {
        BACKEND_IMAGE = 'emp_backend'
        FRONTEND_IMAGE = 'emp_frontend'

        BACKEND = 'emp_backend'
        FRONTEND = 'emp_frontend'

        GIT_REPO = 'https://github.com/azizbrt/employee-management.git'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checkout from GitHub'

                git branch: 'main',
                    credentialsId: 'github-cred',
                    url: "${GIT_REPO}"
            }
        }

        stage('Tests unitaires - Spring Boot') {
            steps {
                dir('emp_backend') {
                    bat 'mvnw.cmd -B -Dtest=EmployeeControllerUnitTest test'
                }
            }
        }

        stage('Tests d’intégration - Spring Boot + H2') {
            steps {
                dir('emp_backend') {
                    bat 'mvnw.cmd -B -Dtest=EmployeeControllerIntegrationTest test'
                }
            }
        }

        stage('Package Backend') {
            steps {
                dir('emp_backend') {
                    bat 'mvnw.cmd -B -DskipTests package'
                }
            }
        }

        stage('Build Docker Image - Backend') {
            steps {
                echo 'Building backend image'

                bat 'docker build -t %BACKEND_IMAGE%:latest %BACKEND%'
            }
        }

        stage('Build Docker Image - Frontend') {
            steps {
                echo 'Building frontend image'

                bat 'docker build -t %FRONTEND_IMAGE%:latest %FRONTEND%'
            }
        }

        stage('Push Docker Image - Backend') {
            steps {
                echo 'Pushing backend image to Docker Hub'

                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-cred',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_PASS'
                )]) {
                    bat '''
                        @echo off
                        echo %DOCKERHUB_PASS% | docker login -u %DOCKERHUB_USER% --password-stdin
                        if errorlevel 1 exit /b 1

                        docker tag %BACKEND_IMAGE%:latest %DOCKERHUB_USER%/%BACKEND_IMAGE%:latest
                        if errorlevel 1 exit /b 1

                        docker push %DOCKERHUB_USER%/%BACKEND_IMAGE%:latest
                        if errorlevel 1 exit /b 1

                        docker logout
                    '''
                }
            }
        }

        stage('Push Docker Image - Frontend') {
            steps {
                echo 'Pushing frontend image to Docker Hub'

                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-cred',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_PASS'
                )]) {
                    bat '''
                        @echo off
                        echo %DOCKERHUB_PASS% | docker login -u %DOCKERHUB_USER% --password-stdin
                        if errorlevel 1 exit /b 1

                        docker tag %FRONTEND_IMAGE%:latest %DOCKERHUB_USER%/%FRONTEND_IMAGE%:latest
                        if errorlevel 1 exit /b 1

                        docker push %DOCKERHUB_USER%/%FRONTEND_IMAGE%:latest
                        if errorlevel 1 exit /b 1

                        docker logout
                    '''
                }
            }
        }

        stage('Déploiement avec Docker Compose') {
            steps {
                bat 'docker compose up -d'
            }
        }
    }

    post {
        always {
            junit testResults: 'emp_backend/target/surefire-reports/*.xml',
                  allowEmptyResults: true
        }

        success {
            echo 'Pipeline terminé : tests validés, images publiées et application déployée.'
        }

        failure {
            echo 'Pipeline en échec : consulter les stages et les rapports de tests.'
        }
    }
}
