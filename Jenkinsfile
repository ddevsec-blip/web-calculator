pipeline {
    agent any
    stages {
        stage ('checkout') {
            steps {
              git branch: 'main', url: 'https://github.com/ddevsec-blip/web-calculator.git'  
            }
        }
        stage ('build') {
            steps {
                sh 'mvn clean install'
            }
        }
    }
}
