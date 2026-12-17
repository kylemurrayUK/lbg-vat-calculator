pipeline {
    agent any
    environment {
        awsCreds            = 'aws_credentials'
        dockerCreds         = credentials('dockerhub_login') // exposes dockerCreds_USR / dockerCreds_PSW
        registry            = "${dockerCreds_USR}/vatcal"
        registryCredentials = "dockerhub_login"
        dockerImage         = "" // set later
        TF_VAR_subnet_id = "subnet-066e1031d4d6028b5"
        TF_VAR_security_group_ids = "sg-06adb6b1c6aa5bdc8"
    }
    stages {
        stage('Run Tests') {
            steps {
                sh 'npm install'
                sh 'npm test'
            }
        }
        stage('Build Image') {
            steps {
                script {
                    dockerImage = docker.build(registry)
                }
            }
        }
        stage('Push Image') {
            steps {
                script {
                    docker.withRegistry("", registryCredentials) {
                        dockerImage.push("${env.BUILD_NUMBER}")
                        dockerImage.push("latest")
                    }
                }
            }
        }
        stage('Clean Up') {
            steps {
                sh "docker image prune --all --force --filter 'until=48h'"
            }
        }
        stage('Provision Server') {
            steps {
                script {
                    withCredentials([file(credentialsId: awsCreds, variable: 'AWS_CREDENTIALS')]) {
                        sh 'rm -f credentials || true'
                        sh 'ln -s "$AWS_CREDENTIALS" credentials'
                        sh 'echo "creds_file = \\"credentials\\"" > terraform.tfvars'
                        sh 'terraform init'
                        sh 'terraform apply --auto-approve'
                    }
                }
            }
        }
    }
}