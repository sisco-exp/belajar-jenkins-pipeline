pipeline {
    agent none
    environment {
        AUTHOR = "Sisco"
        EMAIL = "sisco@mail.com"
    }

//     triggers {
//         cron("*/5 * * * *")
//         // pollSCM("*/5 * * * *")
//         // upstream(upstreamProjects: 'job1,job2', threshold: hudson.model.Result.SUCCESS)
//     }

    parameters {
        string(name: "NAME", defaultValue: "Guest", description: "What is your name")
        text(name: "DESCRIPTION", defaultValue: "Guest", description: "Tell me about yourself")
        booleanParam(name: "DEPLOY", defaultValue: false, description: "Need to deploy?")
        choice(name: "SOCIAL_MEDIA", choices: ['Instagram', 'Facebook', 'Twitter'], description: "Which social media?")
        password(name: "SECRET", defaultValue: "", description: "Encrypt Key")
    }

    options {
        disableConcurrentBuilds()
        timeout(time: 10, unit: 'MINUTES')
        // will cause an error, since the pipeline process is more than 10 seconds
        // timeout(time: 10, unit: 'SECONDS')
    }

    stages {
        stage("Preparation") {
            agent {
                node {
                    label "linux && java11"
                }
            }

            stages {
                stage("Prepare Java") {
                    steps {
                        echo("Prepare Java")
                    }
                }
                stage("Prepare Maven") {
                    steps {
                        echo("Prepare Maven")
                    }
                }
            }
        }

        stage("Parameter") {
            environment {
                APP = credentials("sisco_password")
            }

            agent {
                node {
                    label "linux && java11"
                }
            }

            steps {
                echo ("Hello ${params.NAME}")
                echo ("Description: ${params.DESCRIPTION}")
                echo ("Deploy: ${params.DEPLOY}")
                echo ("Social Media: ${params.SOCIAL_MEDIA}")
                echo ("Secret: ${params.SECRET}")
                echo ("Author: ${AUTHOR}")
                echo ("Email: ${EMAIL}")
                echo ("Start Job: ${env.JOB_NAME}")
                echo ("Start Build: ${env.BUILD_NUMBER}")
                echo ("Branch Name: ${env.BRANCH_NAME}")
                echo ("App User: ${APP_USR}")
                echo ("App Password: ${APP_PSW}")
                sh('echo "App Password: ${APP_PSW}" > "rahasia.txt"')
            }
        }

        stage("Build") {
            agent {
                node {
                    label "linux && java11"
                }
            }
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
            agent {
                node {
                    label "linux && java11"
                }
            }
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
            input {
                message "Can we deploy?"
                ok "Yes, of course"
                submitter "sisco"
                parameters {
                    choice(name: "TARGET_ENV", choices:['DEV','QA','PROD'], description: "Which environment?")
                }
            }
            agent {
                node {
                    label "linux && java11"
                }
            }
            steps {
                echo ("Deploy to ${TARGET_ENV}")
                echo ("Start Deploy")
                sleep(10)
                echo ("Deploy Done")
            }
        }

        stage("Release") {
            when {
                expression {
                return params.DEPLOY}
            }

            agent {
                node {
                    label "linux && java11"
                }
            }
            steps {
                echo ("Release it")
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