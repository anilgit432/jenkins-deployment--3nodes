pipeline{
    agent {
        label 'worker1'
    }
    stages{
        stage('checkout') {
            steps {
                echo 'downloading java code from github'
                checkout scm
            }
        }
        stage ('Build') {
            steps {
                echo 'Building java application'
                sh 'mvn clean package'
            }
        }
        stage ('check war file') {
            steps {
                echo 'checking generated war file'
                sh 'ls -lh target/*.war'
            }
        }
        stage ('save war') {
            steps {
                echo 'saving war file for worker2'
                stash name: 'hello-war'
                includes: 'target/hello.war'
            }
        }
        stage ('Deploy to worker1') {
            steps {
                echo 'Deploying application to worker 1'
                sh 'sudo cp target/hello.war /var/lib/tomcat10/webapps/'
            }
        }
        stage ('Deploy to worker2') {
            steps {
                script {
                    node('worker2') {
                        deleteDir()
                        unstash 'hello-war'

                        echo 'Deploying to Worker 2'
                        sh 'sudo cp target/hello.war /var/lib/tomcat10/webapps/'
                    }
                }
            }
        }
    }
}
