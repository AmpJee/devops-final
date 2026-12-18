pipeline {
    agent any
    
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

        stage('Deploy') {
            steps {
                sh '''
                  mkdir -p /var/lib/jenkins/app
                  cp index.js package.json /var/lib/jenkins/app/
                  cd /var/lib/jenkins/app
                  npm install

                  pkill -f "node index.js" || true
                  JENKINS_NODE_COOKIE=dontKillMe nohup node index.js > app.log 2>&1 &
                  sleep 2
                  curl -f http://localhost:4444
                '''
            }
        }
    }
}