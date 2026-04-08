Desafio Kubernetes - Deal Group
Repositório destinado à solução do desafio de infraestrutura e orquestração utilizando Kubernetes (Minikube).

Estrutura do Projeto
Os manifestos estão numerados para garantir a ordem correta de aplicação:

01-setup.yaml: Criação do Namespace desafio-devops.

02-configuracoes.yaml: ConfigMaps e Secrets.

03-banco.yaml: Deployment e Service do Banco de Dados (PostgreSQL).

04-api.yaml: Deployment e Service da API.

Como rodar o projeto
Aplicar os manifestos:

Bash
kubectl apply -f .
Liberar o acesso à API (LoadBalancer local):
Como o ambiente é local, é necessário rodar o túnel do Minikube:

Bash
minikube tunnel
Acessar a aplicação:
A API estará disponível em: http://localhost

Evidências de Sucesso
Status dos Pods e Serviços
Aqui está o print do cluster rodando com todos os pods em estado Running e o IP externo liberado:

Nota: Para facilitar a gestão, utilizei aliases no terminal como kgp para listar os pods do namespace do projeto de forma rápida.

<img width="706" height="249" alt="image" src="https://github.com/user-attachments/assets/a32867cb-22dc-4f4e-8a5f-64d7947979a6" />

<img width="1365" height="669" alt="image" src="https://github.com/user-attachments/assets/5d48cc06-64a9-45e3-8108-59d714ac7eaf" />

Lições Aprendidas
Neste desafio, pude consolidar conhecimentos sobre:
Orquestração de microsserviços com Kubernetes.
Gestão de segredos e configurações via ConfigMaps e Secrets.
Utilização de Namespaces para isolamento de ambientes.
Exposição de serviços usando LoadBalancer local com Minikube.
