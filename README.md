# Laboratório AWS — Building Highly Available Web Application

Projeto de aprendizado prático sobre **alta disponibilidade** para uma aplicação web na AWS. O laboratório monta uma arquitetura multi-AZ com rede provisionada por **CloudFormation**, banco relacional gerenciado com **Amazon Aurora (MySQL)**, cache com **Amazon ElastiCache (Memcached)**, armazenamento compartilhado com **Amazon EFS**, camada de aplicação em **EC2** atrás de **Application Load Balancer** com **Auto Scaling**, e um teste de resiliência com **AWS Fault Injection Simulator (FIS)**.

> Este repositório documenta minha prática de estudo. O conteúdo foi escrito com minhas próprias palavras e não reproduz texto protegido do material original. Nenhuma credencial, endpoint real, ID de conta ou dado sensível é publicado aqui.

## Objetivos

- Provisionar a rede base (VPC, sub-redes públicas/privadas, roteamento) com CloudFormation.
- Criar um cluster Aurora MySQL Multi-AZ para a camada de dados.
- Criar um cluster ElastiCache (Memcached) para cache de consultas.
- Criar um sistema de arquivos EFS com mount targets em múltiplas AZs.
- Configurar Application Load Balancer e target group para a aplicação.
- Criar launch template e Auto Scaling Group para os servidores web.
- Validar o acesso à aplicação WordPress.
- Executar teste de caos (simulação de falha de AZ) com AWS FIS e observar a recuperação.

## Conceitos praticados

| Conceito | O que foi praticado |
|---|---|
| **Alta disponibilidade** | Componentes distribuídos em múltiplas Availability Zones |
| **Infraestrutura como código** | Pilhas CloudFormation para rede e launch template |
| **Amazon Aurora (MySQL)** | Banco relacional gerenciado com instância writer/reader em AZs diferentes |
| **Amazon ElastiCache** | Cache em memória (Memcached) para reduzir carga no banco |
| **Amazon EFS** | Armazenamento NFS compartilhado entre instâncias da camada de aplicação |
| **Application Load Balancer** | Distribuição de tráfego HTTP e health checks |
| **Auto Scaling Group** | Capacidade mínima/desejada/máxima e reposição automática de instâncias |
| **AWS FIS** | Experimento controlado para validar resiliência (término de instâncias em uma AZ) |
| **WordPress** | Aplicação web usada como carga de exemplo sobre a arquitetura |

## Cenário

Uma empresa fictícia quer migrar um portal web de um data center on-premises para a AWS, buscando menor custo, escalabilidade e resiliência. O portal precisa suportar acesso de clientes, manter dados em banco relacional, compartilhar arquivos entre servidores web e continuar disponível mesmo com falha em uma zona de disponibilidade.

## Arquitetura

![Arquitetura da aplicação web altamente disponível](images/arquitetura-ha-web-app.svg)

Fluxo resumido:

- O usuário acessa o **Application Load Balancer** nas sub-redes públicas.
- O ALB encaminha para instâncias **EC2 (WordPress)** em sub-redes privadas, gerenciadas por um **Auto Scaling Group** em múltiplas AZs.
- A aplicação grava/consulta dados no **Aurora MySQL** (writer/reader Multi-AZ).
- Consultas frequentes podem usar o **ElastiCache (Memcached)**.
- Arquivos compartilhados (uploads/configurações) ficam no **EFS**, montado pelas instâncias em ambas as AZs.
- O **CloudFormation** automatiza a criação da rede e do launch template.
- O **AWS FIS** encerra instâncias em uma AZ para validar a recuperação automática.

## Pré-requisitos

- Conta AWS com permissões para CloudFormation, VPC, EC2, RDS/Aurora, ElastiCache, EFS, ELB, Auto Scaling, IAM e FIS.
- Noções de redes (VPC, sub-redes públicas/privadas, security groups).
- Conhecimento básico de Linux e WordPress.

> Em ambiente de laboratório guiado, alguns recursos/roles podem ser pré-criados. Em conta própria, avalie custos (Aurora, ALB, NAT/EIPs, EC2, FIS) e remova tudo ao final.

## Passo a passo (resumo da prática)

### 1) Rede com CloudFormation

1. No **CloudFormation**, criar pilha a partir do template fornecido (S3 URL).
2. Nomear a pilha (ex.: `VPCStack`) e manter parâmetros padrão.
3. Aguardar `CREATE_COMPLETE`.
4. Conferir recursos e saídas (VPC, sub-redes públicas/privadas, security groups).

### 2) Banco de dados Aurora MySQL

1. No **RDS/Aurora**, criar cluster Aurora compatível com MySQL (provisionado).
2. Configurar identificador, usuário admin e senha segura.
3. Selecionar a VPC do lab e o DB subnet group correto.
4. Desabilitar acesso público e associar o security group do banco.
5. Habilitar implantação Multi-AZ (writer + reader em AZ diferente).
6. Definir nome do banco inicial (ex.: `WPDatabase`) e criar o cluster.
7. Anotar endpoint do writer, usuário e nome do banco.

### 3) Cache com ElastiCache (Memcached)

1. No **ElastiCache**, criar cache Memcached (cluster baseado em nós).
2. Escolher tipo de nó pequeno para teste (ex.: `cache.t3.micro`) e 2 nós.
3. Selecionar o subnet group e o security group de cache.
4. Criar e aguardar disponibilidade.

### 4) Armazenamento compartilhado com EFS

1. No **EFS**, criar file system personalizado.
2. Selecionar a VPC do lab.
3. Criar mount targets nas sub-redes de aplicação em duas AZs.
4. Associar o security group de mount target do EFS (NFS 2049 apenas para a camada de app).
5. Aguardar status `Available` e anotar o File System ID.

### 5) Application Load Balancer e Target Group

1. No **EC2**, criar target group do tipo instância (HTTP), VPC do lab.
2. Configurar health check (ex.: caminho `/wp-login.php`, thresholds/intervalo conforme o lab).
3. Criar Application Load Balancer internet-facing em duas sub-redes públicas.
4. Associar security group do ALB e listener HTTP:80 encaminhando ao target group.
5. Anotar o DNS do ALB.

### 6) Launch template e Auto Scaling Group

1. No **CloudFormation**, criar pilha do launch template (S3 URL) informando parâmetros:
   - endpoint/nome/usuário/senha do banco;
   - DNS do ALB;
   - ID do EFS;
   - credenciais de admin do WordPress (ambiente de lab).
2. Aguardar `CREATE_COMPLETE`.
3. No **EC2 > Auto Scaling Groups**, criar ASG usando o launch template.
4. Selecionar sub-redes privadas de aplicação em duas AZs.
5. Anexar ao target group do ALB e habilitar health checks do ELB.
6. Definir capacidade (ex.: desejada 2, mínima 2, máxima 4) e política de scaling.
7. Adicionar tag de identificação das instâncias.

### 7) Validação da aplicação

1. Confirmar instâncias `InService` no ASG e `Healthy` no target group.
2. Acessar `http://<DNS_DO_ALB>/wp-login.php`.
3. Fazer login no WordPress com o usuário admin configurado.

### 8) Teste de resiliência com AWS FIS

1. No **AWS FIS**, criar template de experimento (ação: `aws:ec2:terminate-instances`).
2. Direcionar instâncias pela tag da aplicação e filtro por AZ/estado `running`.
3. Usar a role IAM do FIS fornecida pelo ambiente.
4. Iniciar o experimento e observar:
   - instâncias da AZ alvo sendo terminadas;
   - ALB mantendo o atendimento pelas instâncias saudáveis;
   - ASG lançando novas instâncias para recuperar a capacidade.
5. Recarregar o site WordPress e confirmar disponibilidade.

## Desafio (opcional)

- Adicionar **Amazon CloudFront** na frente do ALB para melhorar entrega global e cache.
- Configurar o plugin de cache do WordPress para usar o endpoint do **ElastiCache**.

## Resultados esperados

| Verificação | Resultado esperado |
|---|---|
| Pilha de rede | `CREATE_COMPLETE` com VPC/sub-redes/SGs criados |
| Aurora | Cluster Multi-AZ disponível, endpoint writer acessível pela app |
| ElastiCache | Cluster Memcached disponível |
| EFS | File system e mount targets `Available` nas AZs |
| ALB + Target Group | ALB ativo e alvos saudáveis |
| Auto Scaling | 2 instâncias iniciais `InService`, scaling conforme política |
| WordPress | Página de login acessível pelo DNS do ALB |
| FIS | Após término de instâncias em uma AZ, serviço continua e ASG repõe capacidade |

## Boas práticas

- Separar camadas em sub-redes públicas (ALB) e privadas (app/banco/cache/efs).
- Não expor banco de dados nem instâncias de aplicação diretamente à internet.
- Restringir security groups por origem (SG-to-SG) e porta mínima necessária.
- Usar Multi-AZ para banco e distribuir instâncias em pelo menos duas AZs.
- Armazenar credenciais em serviços seguros (ex.: Secrets Manager/SSM) em ambientes reais.
- Habilitar logs, métricas e alarmes para saúde da aplicação e da infraestrutura.
- Testar recuperação com exercícios controlados (chaos engineering) antes de incidentes reais.

## Limpeza

1. Excluir experimento/recursos do FIS (se aplicável).
2. Remover distribuição CloudFront do desafio (se criada).
3. Zerar/Excluir o Auto Scaling Group e aguardar término das instâncias.
4. Excluir o ALB e o target group.
5. Excluir pilha do launch template no CloudFormation.
6. Excluir cluster/instâncias do Aurora e do ElastiCache.
7. Remover mount targets e o EFS.
8. Excluir a pilha de rede no CloudFormation por último.
9. Conferir se não restaram EIPs, volumes ou logs desnecessários.

## Estrutura do repositório

```text
.
├── README.md
├── LICENSE
├── .gitignore
└── images/
    └── arquitetura-ha-web-app.svg
```

## Créditos

Atividade prática de treinamento em AWS realizada como parte do meu aprendizado. Este repositório é um registro pessoal de estudo, escrito com minhas próprias palavras, sem reproduzir conteúdo protegido do material original.

Referências conceituais consultadas: documentação oficial da AWS (Aurora, ElastiCache, EFS, ELB, Auto Scaling, CloudFormation e AWS FIS), disponível em https://docs.aws.amazon.com/.

---

**Data da atividade:** 22 de outubro de 2026.
