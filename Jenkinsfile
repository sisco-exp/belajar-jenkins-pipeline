pipeline {
    agent {
        node {
            label "linux && java11"
        }
    }
    stages {
        stage("Hello") {
            steps {
                echo ("Hello Pipeline")
            }
        }
    }
    post {
        always {
            echo "I always say hello!"
        }
        success {
            echo "Yay, success"
        }
        failure {
            echo "Ops, failure"
        }
        cleanup {
            echo "Not care event success or failed"
        }
    }
}