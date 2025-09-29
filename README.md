# aws-ec2-lab
Repositório de estudos sobre gerenciamento de instâncias EC2 na AWS, incluindo notas, diagramas e exemplos práticos.

# Definição 
EC2 é o servico de AWS, que fornece servidores em nuvem/instanciados

## Aplicações 
- escalabilidade: desenvolver maquinas de acordo com a necessidade.
-   execucao de aplicações: hospedar e-commerce, machine learning, sites, etc.
- controle: controle em todas as etapas da aplicação 
- reducao de custos: consequencia do conceito de nuvem


## Passo a passo

- Selecionar AMI (Windows ou Linux).
- Configurar a instância:
          -Tipo da instância (ex.: t2.micro).
          - Par de chaves (Key Pair) para acesso.
          - Grupo de segurança (regras de tráfego de rede).
          - Perfil de instância (IAM Role para permissões).
Executar a instância diretamente do Visual Studio.
Conectar-se
          - Windows → Remote Desktop Protocol (RDP).
          - Linux → SSH.
Gerenciar ciclo de vida:
         -Parar (mantém).
        -Encerrar (remove instância).

## Precos

Esse link fonece guia e calcudora de precos, para controle e estimativa
https://aws.amazon.com/pt/ec2/pricing/

## Diagrama
<img width="823" height="731" alt="Diagram drawio" src="https://github.com/user-attachments/assets/842da294-e44f-4be8-b9db-76a66e5b29c2" />
