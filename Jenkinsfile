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
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                sh 'node index.test.js'
            }
        }

        stage('Run') {
            steps {
                sh '''
                node index.js &
                PID=$!
                sleep 2
                curl -f http://localhost:4444
                kill $PID
                '''
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }
    }
}