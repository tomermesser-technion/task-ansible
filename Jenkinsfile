pipeline {
    agent { label 'linux' }

    stages {
        stage('Provision dev environment') {
            steps {
                ansiblePlaybook(
                    playbook: 'ansible/provision-dev-env.yml',
                    inventory: 'ansible/inventory/hosts.ini',
                    installation: 'ansible'
                )
            }
        }
    }

    post {
        success {
            echo 'Dev environment ready.'
        }
        failure {
            echo 'Provisioning failed.'
        }
    }
}
