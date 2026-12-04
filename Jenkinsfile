pipeline {
    agent {
        node {
            label "linux && java11"
        }
    }
    stages {
        stage("Build") {
            steps {
                script {
                    for (int i=0; i<10; i++) {
                        echo ("Script ${i}")
                    }
                }
                echo ("Start Build")
                sh("./mvnw clean compile test-compile")
                echo ("Build Done")
            }
        }
        stage("Test") {
            steps {
                script {
                    def myData = [
                        "firstName":"frans",
                        "lastName":"sisco"
                    ]
                    writeJSON(file:"myDataFile.json", json: myData)
                }
                echo ("Start Test")
                sleep(10)
                echo ("Test Done")
            }
        }
        stage("Deploy") {
            steps {
                echo ("Start Deploy")
                sleep(10)
                echo ("Deploy Done")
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