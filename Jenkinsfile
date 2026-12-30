pipeline {
    agent any

    tools {
        jdk 'java-8-openjdk-amd64'
        maven 'Maven3'
    }

    parameters {
        choice(
            name: 'PROJETO',
            choices: [
                'TODOS',
                'ConcessionarioAuto',
                'LoginOAuth2GestaoClientes',
                'Microservico1ProdutorPagamentos',
                'Microservico2ConsumidorPagamentos',
                'SistemaECommerce',
                'SistemaHospitalar',
                'sistemaBancarioJMSJSFMySqlJEE7WildFly20',
                'soap-rest-wildfly20',
                'testeJMSJSF2MavenMySQLJDK8',
                'testeJMSJSFMavenJDK8'
            ],
            description: 'Escolhe o projeto a compilar e fazer deploy (ou TODOS)'
        )
    }

    environment {
        DEPLOY_DIR = '/home/rui/MyJava/programas/Server/wildfly-20.0.1.Final/standalone/deployments'
    }

    stages {
        stage('Preparar Ambiente') {
            steps {
                sh 'java -version'
                sh 'mvn -version'
            }
        }
        stage('Build') {
            steps {
                script {
                    executarMaven('clean compile')
                }
            }
        }
        stage('Testes') {
            steps {
                script {
                    executarMaven('test')
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }
        stage('Empacotar (WAR/JAR)') {
            steps {
                script {
                    executarMaven('package -DskipTests')
                }
            }
        }
        stage('Deploy Local') {
            steps {
                script {
                    def pastas = (params.PROJETO == 'TODOS') ? obterTodosProjetos() : [params.PROJETO]
                    for (pasta in pastas) {
                        sh """
                            if ls ${pasta}/target/*.war 1> /dev/null 2>&1; then
                                echo "A copiar .war de ${pasta} para ${DEPLOY_DIR}..."
                                cp ${pasta}/target/*.war ${DEPLOY_DIR}/
                            else
                                echo "Aviso: Nenhum ficheiro .war encontrado em ${pasta}/target/ (pode ser um projeto .jar)"
                            fi
                        """
                    }
                }
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: '**/target/*.war, **/target/*.jar', allowEmptyArchive: true, fingerprint: true
        }
    }
}

def obterTodosProjetos() {
    return [
        'ConcessionarioAuto',
        'LoginOAuth2GestaoClientes',
        'Microservico1ProdutorPagamentos',
        'Microservico2ConsumidorPagamentos',
        'SistemaECommerce',
        'SistemaHospitalar',
        'sistemaBancarioJMSJSFMySqlJEE7WildFly20',
        'soap-rest-wildfly20',
        'testeJMSJSF2MavenMySQLJDK8',
        'testeJMSJSFMavenJDK8'
    ]
}

def executarMaven(String comando) {
    def pastas = (params.PROJETO == 'TODOS') ? obterTodosProjetos() : [params.PROJETO]
    for (pasta in pastas) {
        if (fileExists("${pasta}/pom.xml")) {
            echo ">>> A executar 'mvn ${comando}' no projeto: ${pasta}"
            dir(pasta) {
                sh "mvn ${comando}"
            }
        } else {
            echo ">>> A ignorar ${pasta} (não tem pom.xml na raiz da pasta)"
        }
    }
}
