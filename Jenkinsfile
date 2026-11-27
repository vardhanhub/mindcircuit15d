pipeline {
    agent any

    environment {
        GIT_BRANCH = 'main'
        GIT_URL = 'https://github.com/vardhanhub/mindcircuit15d.git'
        BUILD_CMD = 'mvn clean install'
        TOMCAT_URL = 'http://44.215.122.194:8090/'
        TOMCAT_CREDENTIALS = 'tomcat'
        CONTEXT_PATH = 'vardhan-app'
        WAR_PATH = '**/*.war'
    }

    stages {

        stage('clone GITHUB CODE') {
            steps {
                echo 'in this stage code will be clone'

                git branch: "${GIT_BRANCH}",
                    url: "${GIT_URL}"
            }
        }

        stage('Building the code') {
            steps {
                echo 'In this stage code will be building'

                sh "${BUILD_CMD}"
            }
        }

        stage('Deploying stage') {
            steps {
                echo 'In this stage .war artifact will be deploying'

                deploy adapters: [
                    tomcat9(
                        alternativeDeploymentContext: '',
                        credentialsId: "${TOMCAT_CREDENTIALS}",
                        path: '',
                        url: "${TOMCAT_URL}"
                    )
                ],
                contextPath: "${CONTEXT_PATH}",
                war: "${WAR_PATH}"
            }
        }
    }
}
