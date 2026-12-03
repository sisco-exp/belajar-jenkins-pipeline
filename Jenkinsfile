pipeline {
    agent {
        node {
            label "linux && java11"
        }
    }
    stages {
        stage("Build") {
            steps {
                echo ("Hello Build")
            }
        }
        stage("Test") {
            steps {
                echo ("Hello Test")
            }
        }
        stage("Deploy") {
            steps {
                echo ("Hello Deploy")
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