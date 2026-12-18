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

        stage('Deploy: target (systemd)') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'jenkins-ssh',
                                                   keyFileVariable: 'SSH_KEY',
                                                   usernameVariable: 'SSH_USER')]) {
                    sh '''
                      SSH_OPTS="-o StrictHostKeyChecking=no -i $SSH_KEY"

                      ssh $SSH_OPTS $SSH_USER@target "mkdir -p ~/app"
                      scp $SSH_OPTS -r index.js node_modules myapp.service $SSH_USER@target:~/app/

                      ssh $SSH_OPTS $SSH_USER@target "
                        pkill -f '[n]ode index.js' || true
                        sudo mv ~/app/myapp.service /etc/systemd/system/myapp.service &&
                        sudo systemctl daemon-reload &&
                        sudo systemctl enable myapp &&
                        sudo systemctl restart myapp
                      "
                      sleep 2
                      ssh $SSH_OPTS $SSH_USER@target "systemctl is-active myapp && curl -f http://localhost:4444"
                    '''
                }
            }
        }
    }
}