pipeline {
    agent any
    tools {
        nodejs 'nodejs'
    }
    
    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Install') {
            steps {
                sh 'npm install express'
            }
        }

        stage('Test') {
            steps {
                sh 'npm --test index.test.js'
            }
        }

        stage('Run') {
            steps {
                sh 'node index.js'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }
    }
}