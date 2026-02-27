pipeline {
    agent any
    
    stages {
        stage('Clonar Repositorio') {
            steps {
                echo 'Clonando el repositorio desde GitHub...'
                // Al usar "Pipeline script from SCM" Jenkins hace el checkout automáticamente
                checkout scm 
            }
        }
        
        stage('Construir Imagen Docker') {
            steps {
                echo 'Simulando la construcción de la imagen de Docker...'
                echo 'Ejecutando: docker build -t mi-app-web:latest .'
            }
        }
        
        stage('Publicar en DockerHub') {
            steps {
                echo 'Simulando la publicación en el registro de contenedores...'
                echo 'Ejecutando: docker login -u $USUARIO_DOCKER'
                echo 'Ejecutando: docker push mi-app-web:latest'
            }
        }
    }
    
    post {
        success {
            echo '¡El pipeline de Entrega Continua (CD) finalizó con éxito!'
        }
    }
}