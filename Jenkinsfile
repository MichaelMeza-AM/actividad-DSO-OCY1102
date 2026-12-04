pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Verificando el codigo fuente'
                sh 'python3 -m py_compile hola.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Ejecutando la prueba unitaria'
                sh 'python3 -m unittest discover -v'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Desplegando la aplicacion de prueba'
                sh '''
                    mkdir -p despliegue
                    cp hola.py despliegue/
                    python3 despliegue/hola.py
                '''
            }
        }
    }
}
