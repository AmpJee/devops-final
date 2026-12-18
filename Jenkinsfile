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

        stage('Deploy: docker') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'jenkins-ssh',
                                                   keyFileVariable: 'SSH_KEY',
                                                   usernameVariable: 'SSH_USER')]) {
                    sh '''
                      SSH_OPTS="-o StrictHostKeyChecking=no -i $SSH_KEY"

                      ssh $SSH_OPTS $SSH_USER@docker "rm -rf ~/docker-app && mkdir -p ~/docker-app"
                      scp $SSH_OPTS -r Dockerfile index.js node_modules $SSH_USER@docker:~/docker-app/

                      ssh $SSH_OPTS $SSH_USER@docker "
                        cd ~/docker-app &&
                        docker build -t myapp:latest . &&
                        (docker rm -f myapp || true) &&
                        docker run -d --name myapp --restart unless-stopped -p 4444:4444 myapp:latest
                      "
                      sleep 3
                      ssh $SSH_OPTS $SSH_USER@docker "docker ps --filter name=myapp && curl -f http://localhost:4444"
                    '''
                }
            }
        }

        stage('Deploy: kubernetes') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'jenkins-ssh',
                                                   keyFileVariable: 'SSH_KEY',
                                                   usernameVariable: 'SSH_USER')]) {
                    sh '''
                      SSH_OPTS="-o StrictHostKeyChecking=no -i $SSH_KEY"

                      # No registry in the lab: move the image built on the docker host into k3s
                      ssh $SSH_OPTS $SSH_USER@docker "docker save myapp:latest -o /tmp/myapp.tar"
                      scp $SSH_OPTS $SSH_USER@docker:/tmp/myapp.tar myapp.tar
                      scp $SSH_OPTS myapp.tar k8s/myapp.yaml $SSH_USER@kubernetes:/tmp/
                      rm -f myapp.tar

                      ssh $SSH_OPTS $SSH_USER@kubernetes "
                        sudo k3s ctr -n k8s.io images import /tmp/myapp.tar &&
                        kubectl apply -f /tmp/myapp.yaml &&
                        kubectl rollout restart deployment/myapp &&
                        kubectl rollout status deployment/myapp --timeout=120s &&
                        echo readyReplicas=\\$(kubectl get deployment myapp -o jsonpath='{.status.readyReplicas}') &&
                        kubectl get endpoints myapp &&
                        curl -f http://localhost:30444
                      "
                    '''
                }
            }
        }
    }
}