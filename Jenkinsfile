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
                withCredentials([sshUserPrivateKey(credentialsId: 'jenkins-ssh',
                                                   keyFileVariable: 'SSH_KEY',
                                                   usernameVariable: 'SSH_USER')]) {
                    sh '''
                      SSH_OPTS="-o StrictHostKeyChecking=no -i $SSH_KEY"

                      ssh $SSH_OPTS $SSH_USER@target "mkdir -p ~/app"
                      scp $SSH_OPTS index.js package.json $SSH_USER@target:~/app/

                      ssh $SSH_OPTS $SSH_USER@target "
                        cd ~/app &&
                        npm install &&
                        (pkill -f 'node index.js' || true) &&
                        nohup node index.js > app.log 2>&1 < /dev/null &
                      "

                      sleep 2
                      ssh $SSH_OPTS $SSH_USER@target "curl -f http://localhost:4444"
                    '''
                }
            }
        }
    }
}