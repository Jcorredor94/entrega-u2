pipeline {
    agent any
    
    environment {
        // Variables de entorno para el registro
        DOCKER_CREDENTIALS_ID = 'dockerhub-creds' // ID de la credencial configurada en Jenkins
        DOCKER_IMAGE = 'tu_usuario_dockerhub/mi-app-web:latest'
    }
    
    stages {
        stage('Clonar Repositorio') {
            steps {
                echo 'Clonando el repositorio desde GitHub...'
                checkout scm
            }
        }
        
        stage('Construir Imagen Docker') {
            steps {
                echo 'Construyendo la imagen de Docker...'
                script {
                    sh 'docker build -t $DOCKER_IMAGE .'
                }
            }
        }
        
        stage('Publicar en DockerHub') {
            steps {
                echo 'Haciendo push de la imagen al registro...'
                script {
                    // Simulación de login y push usando credenciales seguras de Jenkins
                    withCredentials([usernamePassword(credentialsId: env.DOCKER_CREDENTIALS_ID, usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                        sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                        sh 'docker push $DOCKER_IMAGE'
                    }
                }
            }
        }
    }
    
    post {
        success {
            echo '¡El pipeline de Entrega Continua finalizó con éxito!'
        }
        failure {
            echo 'Ocurrió un error en el pipeline CD.'
        }
    }
}