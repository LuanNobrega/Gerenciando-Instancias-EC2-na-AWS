# Notas de Estudo: AWS (Amazon Web Services)

## 1. Amazon EC2 (Elastic Compute Cloud)
O Amazon EC2 representa as máquinas virtuais dentro do ambiente AWS.

* **Sistemas Operacionais:** Disponível para Windows e Linux.
* **Composição:** É composta por recursos de CPU, Memória, Disco, Rede e o Sistema Operacional.
* **Modelo:** Classificado como **IaaS** (Infrastructure as a Service).
* **Seleção de Instância:** É fundamental escolher a instância correta verificando os recursos necessários para o uso, visando sempre a **eficiência operacional** e a **economia**.
* **Tipos de Instância:** Cada instância oferece diferentes equilíbrios de recursos. É necessário entender o problema específico para escolher a opção mais eficiente.
* **Escalabilidade:** Permite realizar mudanças de configuração conhecidas como "Upgrade" (aumento de recursos) ou "Downgrade" (redução de recursos).

### Modelos de Compra:
1.  **Instância sob demanda (On-demand):** Flexibilidade total, paga-se apenas pelo que usa.
2.  **Instância Reservada:** Descontos mediante compromisso de uso de longo prazo (1 a 3 anos).
3.  **Instância SPOT:** Utilização de capacidade ociosa da AWS com preços muito reduzidos, ideal para tarefas que suportam interrupções.

---

## 2. Precificação e Otimização de Recursos

### AWS Pricing Calculator
É a calculadora de preços oficial da AWS. Permite realizar uma **previsão de gastos** a partir das configurações escolhidas, identificando o custo real das máquinas antes da implementação.

### Estratégias de Otimização (Poupando custos):
1.  **Desligar instâncias não utilizadas:** Criar automações para ligar e desligar os recursos apenas quando necessário.
2.  **Remover recursos ociosos:** Verificar constantemente a utilização para garantir que você está pagando apenas pelo que realmente utiliza.
3.  **Escalabilidade de Recursos:**
    * **Vertical (Scale up/down):** Alterar o tamanho/potência de uma única máquina.
    * **Horizontal (Scale out/in):** Adicionar ou remover mais máquinas ao cluster.

---

## 3. Armazenamento na Nuvem

### Amazon EBS (Elastic Block Store)
* Funciona como um **HD externo** para as instâncias EC2.
* **Observação:** Toda instância virtualizada vem com espaço apenas para o Sistema Operacional; o EBS é o volume de armazenamento de dados adicionado.

### Amazon S3 (Simple Storage Service)
Serviço de armazenamento de objetos altamente escalável, seguro e durável. Ideal para organizar e recuperar grandes volumes de dados.

#### Ciclo de Vida e Camadas de Custo (S3):
A escolha da camada depende da frequência de acesso e do tempo de retenção:
* **S3 Standard:** Para acesso frequente (Maior custo).
* **S3 Infrequent Access (IA):** Para dados acessados com menos frequência (mínimo 30 dias).
* **S3 Glacier:** Para arquivamento de longo prazo (1 ano ou mais) com baixo custo e acesso esporádico.

> **Regra Geral:** Quanto maior o tempo de retenção e menor a frequência de acesso, menor o custo de armazenamento.

---

## 4. Gerenciamento de Instâncias e AMI

### Criação de Imagens AMI (Amazon Machine Image)
* **O que é:** Uma AMI é uma cópia (template) de um EC2, criada a partir de uma instância já configurada, em execução ou parada.
* **Tipos:** Podem ser **Públicas** ou **Privadas**.
* **Vantagem:** Facilita a replicação rápida de um ambiente completo.
* **Seleção:** Deve-se escolher uma AMI com base nos requisitos do sistema e da aplicação.

---

## 5. Backups e Snapshots

### Snapshots EBS
* Serviço de **backup nativo** da AWS para volumes EBS.
* Consiste em uma cópia pontual (point-in-time) de um determinado volume.
* **Frequência:** É possível configurar a periodicidade com que os snapshots são tirados automaticamente.
