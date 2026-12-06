@Library('my-shared-library') _

pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: jnlp
    image: jenkins/inbound-agent:latest
    securityContext:
      runAsUser: 0
      privileged: true
    volumeMounts:
    - name: docker-sock
      mountPath: /var/run/docker.sock
    - name: docker-bin
      mountPath: /usr/bin/docker
  volumes:
  - name: docker-sock
    hostPath:
      path: /var/run/docker.sock
  - name: docker-bin
    hostPath:
      path: /usr/bin/docker
'''
        }
    }

    options {
        skipDefaultCheckout()
    }

    parameters {
        string(name: 'APP_NAME', defaultValue: 'python-devops-pipeline', description: 'Name of the application / Docker image')
        string(name: 'DOCKER_USER', defaultValue: 'hillel456', description: 'Docker Hub Username')
        string(name: 'GITOPS_REPO_PATH', defaultValue: 'github.com/hshemasian/gitops.git', description: 'GitOps repository path')
        string(name: 'DEPARTMENT', defaultValue: 'hr', description: 'Target department / Kubernetes namespace')
        string(name: 'ENV', defaultValue: 'dev', description: 'Target environment (dev, qa, prd)')
    }

    environment {
        DOCKERHUB_CRED = credentials('dockerhub-credentials')
        GITHUB_CRED    = credentials('github-cred')

        IMAGE_NAME     = "${params.DOCKER_USER}/${params.APP_NAME}"
        GITOPS_REPO    = "${params.GITOPS_REPO_PATH}"
        FAILED_STAGE   = 'Unknown'
        ERROR_DETAILS  = 'Check Jenkins Console Output'
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    env.FAILED_STAGE = 'Checkout'
                    try {
                        checkout scm
                    } catch (Exception e) {
                        env.ERROR_DETAILS = e.getMessage()
                        throw e
                    }
                }
            }
        }

        stage('Prepare Tag') {
            steps {
                script {
                    env.FAILED_STAGE = 'Prepare Tag'
                    try {
                        env.IMAGE_TAG = "build-${env.BUILD_NUMBER}_${new Date().format('yyyy-MM-dd_HH-mm-ss')}"
                        echo "Generated Image Tag: ${env.IMAGE_TAG}"
                    } catch (Exception e) {
                        env.ERROR_DETAILS = e.getMessage()
                        throw e
                    }
                }
            }
        }

        stage('Code Quality & Linting') {
            steps {
                script {
                    env.FAILED_STAGE = 'Code Quality & Linting'
                    try {
                        codeQuality(type: 'python')
                    } catch (Exception e) {
                        env.ERROR_DETAILS = e.getMessage()
                        throw e
                    }
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    env.FAILED_STAGE = 'Build Docker Image'
                    try {
                        myLibrary.buildApp("${IMAGE_NAME}:${env.IMAGE_TAG}")
                    } catch (Exception e) {
                        env.ERROR_DETAILS = e.getMessage()
                        throw e
                    }
                }
            }
        }

        stage('Smoke Test') {
            steps {
                script {
                    env.FAILED_STAGE = 'Smoke Test'
                    try {
                        sh """
                            docker rm -f smoke-${env.BUILD_NUMBER} || true
                            docker run -d --name smoke-${env.BUILD_NUMBER} ${IMAGE_NAME}:${env.IMAGE_TAG}
                            sleep 5
                            docker exec smoke-${env.BUILD_NUMBER} python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/')"
                        """
                    } catch (Exception e) {
                        env.ERROR_DETAILS = e.getMessage()
                        throw e
                    }
                }
            }
            post {
                always {
                    sh "docker rm -f smoke-${env.BUILD_NUMBER} || true"
                }
            }
        }

        stage('Security Scan') {
            steps {
                script {
                    env.FAILED_STAGE = 'Security Scan'
                    try {
                        securityScan("${IMAGE_NAME}:${env.IMAGE_TAG}")
                    } catch (Exception e) {
                        env.ERROR_DETAILS = e.getMessage()
                        throw e
                    }
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    env.FAILED_STAGE = 'Push to Docker Hub'
                    try {
                        sh """
                            echo \$DOCKERHUB_CRED_PSW | docker login -u \$DOCKERHUB_CRED_USR --password-stdin
                            docker push ${IMAGE_NAME}:${env.IMAGE_TAG}
                        """
                    } catch (Exception e) {
                        env.ERROR_DETAILS = e.getMessage()
                        throw e
                    }
                }
            }
        }

        stage('Update & Render Helm Chart for ArgoCD') {
            steps {
                script {
                    env.FAILED_STAGE = 'Update & Render Helm Chart for ArgoCD'
                    try {
                        sh """
                            git config --global user.email "jenkins@ci-cd.com"
                            git config --global user.name "Jenkins CI"

                            rm -rf gitops-dir
                            git clone https://${GITHUB_CRED_USR}:${GITHUB_CRED_PSW}@${GITOPS_REPO} gitops-dir

                            curl -sSL https://get.helm.sh/helm-v3.16.1-linux-amd64.tar.gz | tar xz -C /tmp

                            mkdir -p gitops-dir/systems/${params.DEPARTMENT}/${params.ENV}
                            /tmp/linux-amd64/helm template ${params.APP_NAME} ./chart --set image.tag=${env.IMAGE_TAG} > gitops-dir/systems/${params.DEPARTMENT}/${params.ENV}/${params.APP_NAME}.yaml

                            cd gitops-dir
                            git add .
                            git commit -m "CI: Update image tag to ${env.IMAGE_TAG}"
                            git push https://${GITHUB_CRED_USR}:${GITHUB_CRED_PSW}@${GITOPS_REPO} main
                        """
                    } catch (Exception e) {
                        env.ERROR_DETAILS = e.getMessage()
                        throw e
                    }
                }
            }
        }
    }

    post {
        success {
            slackSend(
                channel: '#new-channel',
                color: 'good',
                message: "SUCCESS: Pipeline '${env.JOB_NAME}' (#${env.BUILD_NUMBER}) finished! Image: `${IMAGE_NAME}:${env.IMAGE_TAG}` (<${env.BUILD_URL}|Open Build>)"
            )
        }
        failure {
            slackSend(
                channel: '#new-channel',
                color: 'danger',
                message: """FAILED: Pipeline '${env.JOB_NAME}' (#${env.BUILD_NUMBER}) failed!
*Failed Stage:* ${env.FAILED_STAGE}
*Error:* ${env.ERROR_DETAILS}
<${env.BUILD_URL}console|Open Console Logs>"""
            )
        }
        always {
            script {
                myLibrary.cleanup()
            }
            deleteDir()
        }
    }
}
