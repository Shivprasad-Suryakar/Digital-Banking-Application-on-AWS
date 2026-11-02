pipeline {

 agent any

 stages {

 stage('Build') {
  steps {
   sh 'mvn clean package'
  }
 }

 stage('Docker Build') {
  steps {
   sh 'docker build -t banking-app backend/'
  }
 }

 stage('Deploy') {
  steps {
   sh 'kubectl apply -f kubernetes/'
  }
 }

 }

}
