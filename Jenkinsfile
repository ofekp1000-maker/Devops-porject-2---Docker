pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: docker
      image: docker:24.0.5-dind
      securityContext:
        privileged: true
      env:
        - name: DOCKER_TLS_CERTDIR
          value: ""
    - name: helm
      image: alpine/helm:3.12.3
      command:
        - cat
      tty: true
'''
        }
    }

    environment {
        DOCKER_IMAGE = 'ofekp002/my-python-app'
        RELEASE_NAME = 'my-release'
        CHART_DIR    = './python-app-chart'
        GITOPS_REPO  = 'github.com/ofekp1000-maker/gitops-repo.git'
        DEPARTMENT   = 'digital'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                container('docker') {
                    echo 'Waiting for Docker daemon to initialize...'
                    sh 'sleep 15'
                    echo 'Building the Docker image...'
                    sh "docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} -t ${DOCKER_IMAGE}:latest ."
                }
            }
        }

        stage('Test & Security Scan') {
            parallel {
                stage('Smoke Test') {
                    steps {
                        container('docker') {
                            sh '''
                                set -e
                                trap 'docker rm -f smoke >/dev/null 2>&1 || true' EXIT
                                docker run -d --name smoke "$DOCKER_IMAGE:$BUILD_NUMBER"
                                sleep 3
                                docker exec smoke python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:5000/').read())"
                            '''
                        }
                    }
                }

                stage('Security Scan (Trivy)') {
                    steps {
                        container('docker') {
                            sh "docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:0.50.1 image --exit-code 1 --ignore-unfixed --severity CRITICAL ${DOCKER_IMAGE}:${BUILD_NUMBER}"
                        }
                    }
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                container('docker') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'docker-credentials',
                            usernameVariable: 'DOCKER_USER',
                            passwordVariable: 'DOCKER_PASS'
                        )
                    ]) {
                        echo 'Logging in and pushing to Docker Hub...'
                        sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                        sh "docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}"
                        sh "docker push ${DOCKER_IMAGE}:latest"
                    }
                }
            }
        }

        stage('Update GitOps') {
            steps {
                container('helm') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'github-credentials',
                            usernameVariable: 'GIT_USER',
                            passwordVariable: 'GIT_TOKEN'
                        )
                    ]) {
                        sh '''
                            set -e
                            rm -rf gitops
                            git clone "https://$GIT_USER:$GIT_TOKEN@$GITOPS_REPO" gitops
                            mkdir -p "gitops/systems/$DEPARTMENT/dev"
                            helm template "$RELEASE_NAME" "$CHART_DIR" --set image.tag="$BUILD_NUMBER" > "gitops/systems/$DEPARTMENT/dev/$RELEASE_NAME.yaml"
                            cd gitops
                            git config user.email "jenkins@ci.local"
                            git config user.name "jenkins"
                            git add "systems/$DEPARTMENT/dev/$RELEASE_NAME.yaml"
                            git commit -m "Update $RELEASE_NAME to build $BUILD_NUMBER"
                            git push origin main
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
        }
        failure {
            echo "Pipeline failed: ${env.JOB_NAME} #${env.BUILD_NUMBER} - ${env.BUILD_URL}"
        }
    }
}