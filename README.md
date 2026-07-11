# Anotações de Aula: Infraestrutura Automatizada com AWS CloudFormation

> **Desafio DIO:** Criar um repositório organizado contendo anotações e insights práticos adquiridos durante as aulas sobre AWS CloudFormation.

---

# O que é o CloudFormation? (Resumão)
* É o serviço da AWS para **IaC (Infrastructure as Code)**.
* Permite modelar, provisionar e gerenciar recursos da AWS usando arquivos de texto (**YAML** ou **JSON**).
* **Vantagem principal:** Em vez de ficar clicando no console da AWS para criar servidores, bancos de dados, etc., a gente escreve um script e a AWS cria tudo sozinha de forma idêntica e segura.

---

# Estrutura Básica de um Template (O que não pode faltar)
Nas aulas, vi que um arquivo do CloudFormation é dividido em seções. As mais importantes que usei:
* `AWSTemplateFormatVersion`: Versão do formato (padrão `2010-09-09`).
* `Description`: Um texto simples explicando o que esse código vai criar.
* `Parameters`: Elementos dinâmicos (inputs). Permite que o usuário mude coisas (como o tipo de instância) na hora de rodar, sem mexer no código.
* `Resources` (**OBRIGATÓRIO**): Onde a mágica acontece. É aqui que declaramos quais serviços queremos criar (ex: EC2, S3, RDS).
* `Outputs`: Valores que o CloudFormation devolve na tela depois que termina de criar tudo (ex: o IP público do servidor que foi criado).

---

# Meu Código Base (Laboratório Prático)
Aqui está o rascunho do template que estrutura uma instância EC2 (Servidor Web) básica com um grupo de segurança:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Meu primeiro laboratório de IaC - Servidor EC2 Automatizado'

Resources:
  # 1. Criando a máquina virtual (EC2)
  InstanciaServidorWeb:
    Type: 'AWS::EC2::Instance'
    Properties:
      InstanceType: t2.micro
      ImageId: ami-0c55b159cbfafe1f0 # ID da Imagem Amazon Linux 2 (varia por região)
      SecurityGroups:
        - !Ref GrupoSegurancaWeb

  # 2. Criando o "Firewall" (Security Group)
  GrupoSegurancaWeb:
    Type: 'AWS::EC2::SecurityGroup'
    Properties:
      GroupDescription: 'Anotacao: Liberando portas HTTP (80) e SSH (22)'
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0 # Permite SSH de qualquer lugar (cuidado em prod!)
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0 # Permite tráfego web público
