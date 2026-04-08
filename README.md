## Desafio Kubernetes: API e Banco de Dados

Este projeto demonstra a orquestração de uma arquitetura multicamadas utilizando Kubernetes. O objetivo foi consolidar conhecimentos em deploy de aplicações, gerenciamento de estados, segredos e comunicação interna entre serviços.

### Arquitetura do Projeto
A solução consiste em uma API conectada a um banco de dados PostgreSQL, utilizando os seguintes objetos do Kubernetes:

* Namespace: Isolamento do ambiente para organização dos recursos.
* ConfigMaps e Secrets: Gerenciamento de variáveis de configuração e senhas.
* PersistentVolumeClaim (PVC): Garantia de que os dados do banco não sejam perdidos ao reiniciar o container.
* Deployments: Controle de réplicas e resiliência da aplicação.
* Services: Comunicação interna e exposição da API para acesso externo.

### Tecnologias Utilizadas
* Minikube
* Kubectl
* Docker

### Como Executar

1. Inicie o cluster local com o comando minikube start.
2. Aplique os arquivos de configuração na ordem correta (setup, configuracoes, banco e api) utilizando kubectl apply -f.
3. Acesse a aplicação com o comando minikube service api-publica -n desafio-devops.

---

Projeto desenvolvido por João Breno da Silva como parte dos estudos em DevOps na Deal Group.
