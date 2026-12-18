pipeline {
    agent any

    stages {
        stage('Install') {
            steps {
                sh 'npm npm install express'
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