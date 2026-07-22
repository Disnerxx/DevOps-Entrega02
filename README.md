# Lista de Tarefas - DevOps (Entrega 02)

## Descrição
Esta é uma aplicação de Lista de Tarefas desenvolvida como API REST que demonstra a implementação de um fluxo completo de CI/CD, e a orquestração em contêineres.

## Tecnologias Utilizadas
* Python 3.12
* FastAPI (Framework web)
* Docker (Conteinerização)
* Kubernetes / Minikube (Orquestração local)
* GitHub Actions (Pipeline de CI/CD)

## Instruções para Execução Local
Para rodar este projeto localmente em um ambiente Kubernetes (Minikube), siga os passos:

1. Inicie o cluster local:
   `minikube start`

2. Aplique os manifestos do Kubernetes:
   `kubectl apply -f k8s/pod.yaml`
   `kubectl apply -f k8s/service.yaml`

3. Verifique se o Pod está em execução:
   `kubectl get pods`

4. Crie o túnel para acessar a aplicação:
   `kubectl port-forward svc/svc-tarefas 8080:80`

5. Acesse a documentação da API no navegador:
   `http://localhost:8080/docs`
