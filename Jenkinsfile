pipeline {
    agent any

    tools {
        // Nome configurado em Manage Jenkins > Tools
        jdk 'java-8-openjdk-amd64'
    }

    environment {
        // Ajuste para o caminho da pasta de deploy do seu servidor local:
        // Tomcat: /opt/tomcat/webapps/
        // WildFly: /opt/wildfly/standalone/deployments/
        // GlassFish/Payara: /opt/glassfish5/glassfish/domains/domain1/autodeploy/
        DEPLOY_DIR = '/home/rui/MyJava/programas/Server/wildfly-20.0.1.Final/standalone/deployments'
    }

    stages {
        stage('Preparar Ambiente') {
            steps {
                sh 'java -version'
                sh 'chmod +x mvnw'
            }
        }
        stage('Build') {
            steps {
                echo 'A compilar o projeto JEE 8...'
                sh './mvnw clean compile'
            }
        }
        stage('Testes') {
            steps {
                echo 'A executar testes unitários...'
                sh './mvnw test'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }
        stage('Empacotar (WAR)') {
            steps {
                echo 'A gerar o ficheiro .war...'
                sh './mvnw package -DskipTests'
            }
        }
        stage('Deploy Local') {
            steps {
                echo "A copiar o .war para ${DEPLOY_DIR}..."
                sh "cp target/*.war ${DEPLOY_DIR}/"
            }
        }
    }

    post {
        success {
            // Guarda uma cópia do .war no próprio histórico do Jenkins
            archiveArtifacts artifacts: 'target/*.war', fingerprint: true
        }
    }
}
