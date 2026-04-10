node {
    stage('Preparation') {
        checkout scm
    }
    stage('Build') {
        sh "mvn -Dmaven.test.failure.ignore clean package"
    }
    stage('Build image') {
        sh "docker build -t zheltyshevas/organizationservice:latest ."
    }
    stage('Push image') {
        sh "docker push zheltyshevas/organizationservice:latest"
    }
    stage('Kubernetes deploy') {
        withKubeConfig([credentialsId: 'minikube-jenkins-robot', serverUrl: 'https://minikube:8443']) {
            sh 'kubectl apply -f organizationservice-deployment.yaml,organizationservice-service.yaml'
        }
    }
}
