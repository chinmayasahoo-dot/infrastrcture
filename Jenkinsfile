
pipeline {
    agent {
        label 'terraform-node'
    }

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['Development', 'Testing', 'Production'],
            description: 'Select Terraform Environment'
        )

        choice(
            name: 'ACTION',
            choices: ['plan', 'apply'],
            description: 'Select Terraform Action'
        )
    }

    environment {
        AWS_DEFAULT_REGION = 'ap-south-1'
        AWS_REGION         = 'ap-south-1'
        TF_IN_AUTOMATION   = 'true'
        TF_DIR             = "terraform/environments/${params.ENVIRONMENT}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Terraform Version') {
            steps {
                sh 'terraform version'
            }
        }

        stage('Terraform Init') {
            steps {
                dir("${TF_DIR}") {
                    sh 'terraform init -reconfigure -backend-config=backend.hcl'
                }
            }
        }

        stage('Terraform Validate') {
            steps {
                dir("${TF_DIR}") {
                    sh 'terraform validate'
                }
            }
        }

        stage('Terraform Plan') {
            steps {
                dir("${TF_DIR}") {
                    sh 'terraform plan -out=tfplan'
                }
            }
        }

        stage('Terraform Apply') {
            when {
                expression { params.ACTION == 'apply' }
            }
            steps {
                input message: 'Do you want to apply Terraform changes?',
                      ok: 'Approve'

                dir("${TF_DIR}") {
                    sh 'terraform apply -auto-approve tfplan'
                }
            }
        }
    }

    post {
        success {
            echo 'Terraform Pipeline Successful!'
        }

        failure {
            echo 'Terraform Pipeline Failed!'
        }

        always {
            echo 'Pipeline Execution Completed.'
        }
    }
}
