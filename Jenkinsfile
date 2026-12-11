pipeline {
    agent {
        docker { image 'devops-agent:latest' }
    }

    environment {
        APELLIDO = "cabrera"
        ACR_NAME = "acrcabrera"
        ACR_LOGIN_SERVER = "${ACR_NAME}.azurecr.io"
        IMAGE_NAME = "my-nodejs-app-${APELLIDO}"
        RESOURCE_GROUP = "rg-cicd-terraform-app-cabrera"
        AKS_NAME = "aks-dev-cabrera"
    }

    stages {

        stage('[CI] Instalar dependencias') {
            steps {
                sh 'npm install'
            }
        }

        stage('[CI] Pruebas unitarias') {
            steps {
                sh 'npm run test:unit'
            }
        }

        stage('[CI] Pruebas de integración') {
            steps {
                sh 'npm run test:integration'
            }
        }

        stage('[CI] Azure Login') {
            steps {
                withCredentials([
                    string(credentialsId: 'azure-clientId',       variable: 'AZ_CLIENT_ID'),
                    string(credentialsId: 'azure-clientSecret',   variable: 'AZ_CLIENT_SECRET'),
                    string(credentialsId: 'azure-tenantId',       variable: 'AZ_TENANT_ID'),
                    string(credentialsId: 'azure-subscriptionId', variable: 'AZ_SUBSCRIPTION_ID')
                ]) {
                    sh '''
                      az login --service-principal \
                        --username="$AZ_CLIENT_ID" \
                        --password="$AZ_CLIENT_SECRET" \
                        --tenant="$AZ_TENANT_ID"
                      az account set --subscription $AZ_SUBSCRIPTION_ID
                    '''
                }
            }
        }

        stage('[CI] AKS Credentials') {
            steps {
                sh '''
                  az aks get-credentials \
                    --resource-group $RESOURCE_GROUP \
                    --name $AKS_NAME \
                    --overwrite-existing
                '''
            }
        }

        stage('[CI] Generar ID corto del commit') {
            steps {
                script {
                    env.IMAGE_TAG = sh(script: "git rev-parse --short HEAD", returnStdout: true).trim()
                    echo "IMAGE_TAG generado: ${env.IMAGE_TAG}"
                }
            }
        }

        stage('[CI] Build and Push Docker Image') {
            steps {
                sh '''
                  az acr login --name $ACR_NAME
                  docker build -t $ACR_LOGIN_SERVER/$IMAGE_NAME:$IMAGE_TAG .
                  docker push $ACR_LOGIN_SERVER/$IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        // ---------------- DEV ----------------
        stage('[CD-DEV] Deploy a AKS') {
            steps {
                script {
                    env.API_PROVIDER_URL = "https://dev.api.com"
                    env.ENV = "dev"
                }
                sh '''
                  envsubst < k8s.yml > k8s-$ENV.yml
                  az aks command invoke \
                    --resource-group $RESOURCE_GROUP \
                    --name $AKS_NAME \
                    --command "kubectl apply -f k8s-$ENV.yml" \
                    --file k8s-$ENV.yml
                '''
            }
        }

        stage('[CD-DEV] Imprimir IP del servicio') {
            steps {
                sh '''
                  SERVICE_NAME="my-nodejs-service-${APELLIDO}-${ENV}"
                  for i in 1 2 3 4 5 6 7 8 9 10 11 12; do
                    LB_IP=$(kubectl get svc $SERVICE_NAME -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
                    [ -n "$LB_IP" ] && break
                    echo "Intento $i: IP aún no asignada, esperando 10s..."
                    sleep 10
                  done
                  echo ">>> [DEV] IP del servicio: $LB_IP"
                '''
            }
        }

        // ---------------- QA ----------------
        stage('Aprobación QA') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: '¿Aprobar despliegue a QA?', ok: 'Aprobar'
                }
            }
        }

        stage('[CD-QA] Deploy a AKS') {
            steps {
                script {
                    env.API_PROVIDER_URL = "https://qa.api.com"
                    env.ENV = "qa"
                }
                sh '''
                  envsubst < k8s.yml > k8s-$ENV.yml
                  az aks command invoke \
                    --resource-group $RESOURCE_GROUP \
                    --name $AKS_NAME \
                    --command "kubectl apply -f k8s-$ENV.yml" \
                    --file k8s-$ENV.yml
                '''
            }
        }

        stage('[CD-QA] Imprimir IP del servicio') {
            steps {
                sh '''
                  SERVICE_NAME="my-nodejs-service-${APELLIDO}-${ENV}"
                  for i in 1 2 3 4 5 6 7 8 9 10 11 12; do
                    LB_IP=$(kubectl get svc $SERVICE_NAME -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
                    [ -n "$LB_IP" ] && break
                    echo "Intento $i: IP aún no asignada, esperando 10s..."
                    sleep 10
                  done
                  echo ">>> [QA] IP del servicio: $LB_IP"
                '''
            }
        }

        // ---------------- PRD ----------------
        stage('Aprobación PRD') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: '¿Aprobar despliegue a PRD?', ok: 'Aprobar'
                }
            }
        }

        stage('[CD-PRD] Deploy a AKS') {
            steps {
                script {
                    env.API_PROVIDER_URL = "https://api.com"
                    env.ENV = "prd"
                }
                sh '''
                  envsubst < k8s.yml > k8s-$ENV.yml
                  az aks command invoke \
                    --resource-group $RESOURCE_GROUP \
                    --name $AKS_NAME \
                    --command "kubectl apply -f k8s-$ENV.yml" \
                    --file k8s-$ENV.yml
                '''
            }
        }

        stage('[CD-PRD] Imprimir IP del servicio') {
            steps {
                sh '''
                  SERVICE_NAME="my-nodejs-service-${APELLIDO}-${ENV}"
                  for i in 1 2 3 4 5 6 7 8 9 10 11 12; do
                    LB_IP=$(kubectl get svc $SERVICE_NAME -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
                    [ -n "$LB_IP" ] && break
                    echo "Intento $i: IP aún no asignada, esperando 10s..."
                    sleep 10
                  done
                  echo ">>> [PRD] IP del servicio: $LB_IP"
                '''
            }
        }
    }
}
