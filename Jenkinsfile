pipeline {
    agent any

    stages {
        stage('clone GITHUB CODE') {
            steps {
                echo 'in this stage code will be clone'
				git branch: 'main', url: 'https://github.com/vardhanhub/mindcircuit15d.git'
				
            }
        }
        stage('Building the code') {
            steps {
                echo 'In this stage code will be building'
				sh 'mvn clean install'
				
            }
        }
		stage('Deploying stage') {
            steps {
                echo 'In this stage .war artifact will be deploying'
				deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'tomcat', path: '', url: 'http://54.198.92.175:8081/')], contextPath: 'vardhan-mc', war: '**/*.war'
				
            }
        }
    }
}
