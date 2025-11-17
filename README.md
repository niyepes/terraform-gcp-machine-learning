# Infraestructura GCP (Cloud Run + API Gateway) con Terraform

Este repositorio contiene el código para desplegar un modelo de machine learning en una aplicación de python dockerizada, que se ejecuta en serverless, mediante el llamado a una API Gateway, con autenticación en IAM

![Imagen1](diagrama-gcp.svg)

## Requisitos
- Terraform (>= 1.0 recomendado)
- Google Cloud SDK (`gcloud`)
- Credenciales de servicio de GCP o `gcloud auth application-default login`
- Docker

## Comprobar versiones
```bash
terraform -version
python --version
gcloud --version
docker --version

