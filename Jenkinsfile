pipeline {
    agent any

    environment {
        NAME = "spring-app"
        VERSION = "${env.BUILD_ID}"
        GIT_COMMIT = sh(returnStdout: true, script: 'git rev-parse HEAD').trim()
        IMAGE_REPO = "localhost:5001"
        GIT_REPO_NAME = "devops-cd-manifests"
        GIT_USER_NAME = "manchido"
        MANIFEST_DIR = "devops-cd-manifests"
    }

    tools {
        maven 'maven-3.8.6'
    }

    stages {
        stage('Build & JUnit Test') {
            steps {
                sh 'mvn clean install'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-server') {
                    sh '''mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar \
                        -Dsonar.projectKey=gitops-with-argocd \
                        -Dsonar.projectName='gitops-with-argocd' \
                        -Dsonar.host.url=$SONAR_HOST_URL \
                        -Dsonar.token=$SONAR_AUTH_TOKEN'''
                }
            }
        }

        stage("Quality Gate") {
            steps {
                timeout(time: 1, unit: 'HOURS') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Upload jar to Nexus') {
            steps {
                withVault(configuration: [skipSslVerification: true, timeout: 60, vaultCredentialId: 'vault-token', vaultUrl: 'http://127.0.0.1:8200'], vaultSecrets: [[path: 'secrets/creds/nexus', engineVersion: 1, secretValues: [[vaultKey: 'username', envVar: 'NEXUS_USER'], [vaultKey: 'password', envVar: 'NEXUS_PASS']]]]) {
                    sh 'curl -sf -u "$NEXUS_USER:$NEXUS_PASS" --upload-file target/insure-me-1.0.jar http://localhost:8081/repository/raw-hosted/insure-me/insure-me-1.0-${VERSION}.jar'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t ${IMAGE_REPO}/${NAME}:${VERSION}-${GIT_COMMIT} .'
            }
        }

        stage('Docker Image Scan') {
            steps {
                sh 'trivy image --format json --output report.json ${IMAGE_REPO}/${NAME}:${VERSION}-${GIT_COMMIT}'
            }
        }

        stage('Archive Trivy report') {
            steps {
                archiveArtifacts artifacts: 'report.json', fingerprint: true
            }
        }

        stage('Docker Image Push') {
            steps {
                sh 'docker push ${IMAGE_REPO}/${NAME}:${VERSION}-${GIT_COMMIT}'
            }
        }

        stage('Clone/Pull k8s deployment repo') {
            steps {
                script {
                    if (fileExists("${MANIFEST_DIR}")) {
                        dir("${MANIFEST_DIR}") {
                            sh 'git pull'
                        }
                    } else {
                        sh "git clone https://github.com/${GIT_USER_NAME}/${GIT_REPO_NAME}.git ${MANIFEST_DIR}"
                    }
                }
            }
        }

        stage('Update deployment manifest') {
            steps {
                dir("${MANIFEST_DIR}/yamls") {
                    sh "sed -i '' 's#image: localhost:5001/spring-app.*#image: ${IMAGE_REPO}/${NAME}:${VERSION}-${GIT_COMMIT}#' deployment.yaml"
                    sh 'cat deployment.yaml'
                }
            }
        }

        stage('Commit & push manifest change') {
            steps {
                withCredentials([string(credentialsId: 'GITHUB_TOKEN', variable: 'GITHUB_TOKEN')]) {
                    dir("${MANIFEST_DIR}") {
                        sh 'git add yamls/deployment.yaml'
                        sh "git commit -m 'Update image to ${VERSION}-${GIT_COMMIT}'"
                        sh 'git push https://${GITHUB_TOKEN}@github.com/${GIT_USER_NAME}/${GIT_REPO_NAME}.git main'
                    }
                }
            }
        }
    }
}
