node {
    stage('Preparation') {
        checkout scm
    }
    stage('Build') {
        sh "mvn -Dmaven.test.failure.ignore clean package"
    }
    stage('Build image') {
        sh "docker build -t zheltyshevas/organizationservice:0.0.1 ."
    }
    stage('Push image') {
        sh "docker push zheltyshevas/organizationservice:0.0.1"
    }
    stage('Kubernetes deploy') {
        withKubeConfig([credentialsId: 'minikube-jenkins-robot', serverUrl: 'https://minikube:8443']) {
            sh 'kubectl apply -f organizationservice-deployment.yaml,organizationservice-service.yaml'
        }
    }
}
