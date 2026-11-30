pipeline {
    agent any
    stages {
        stage ('checkout') {
            steps {
              git branch: 'main', url: 'https://github.com/ddevsec-blip/web-calculator.git'  
            }
        }
    }
}
