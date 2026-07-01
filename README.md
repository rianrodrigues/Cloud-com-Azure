# 🌩️ Cloud com Azure - AZ900

> Repositório para documentar e demonstrar os conhecimentos adquiridos sobre computação em nuvem com Microsoft Azure, certificação AZ900 e modelos de hospedagem (IaaS, PaaS, SaaS).

## 📚 Sumário

- [O que é Computação em Nuvem?](#o-que-é-computação-em-nuvem)
- [Modelos de Serviço](#modelos-de-serviço)
  - [IaaS - Infrastructure as a Service](#iaas---infrastructure-as-a-service)
  - [PaaS - Platform as a Service](#paas---platform-as-a-service)
  - [SaaS - Software as a Service](#saas---software-as-a-service)
- [Introdução ao Azure](#introdução-ao-azure)
- [Configuração do Ambiente](#configuração-do-ambiente)
- [Projetos Práticos](#projetos-práticos)
- [Referências e Recursos](#referências-e-recursos)

---

## 🌐 O que é Computação em Nuvem?

Computação em nuvem é a entrega de recursos de computação (servidores, armazenamento, banco de dados, software) pela internet. Em vez de manter servidores físicos em sua organização, você usa recursos fornecidos por provedores de nuvem como a **Microsoft Azure**.

### Vantagens:

✅ **Escalabilidade** - Ajuste recursos conforme necessário  
✅ **Flexibilidade** - Acesse de qualquer lugar  
✅ **Custo-efetivo** - Pague apenas pelo que usar  
✅ **Confiabilidade** - Infraestrutura robusta e redundância  
✅ **Manutenção reduzida** - O provedor cuida da infraestrutura  

---

## 🏗️ Modelos de Serviço

### IaaS - Infrastructure as a Service

**O que é?** Você aluga infraestrutura de TI (servidores, armazenamento, rede). Você gerencia aplicações, dados, runtime, middleware e SO.

**Responsabilidades:**
- ❌ Azure gerencia: Datacenter, Hardware, Rede
- ✅ Você gerencia: SO, Middleware, Runtime, Aplicações, Dados

**Exemplo prático no Azure:**
- **Azure Virtual Machines** - Servidores virtuais personalizáveis
- **Azure Storage** - Armazenamento em nuvem

**Quando usar:**
- Você precisa de controle total sobre o SO
- Aplicações legadas que precisam ser migradas
- Desenvolvimento e teste de aplicações

**Exemplo de uso:**

```bash
# Criar uma máquina virtual Windows Server no Azure
az vm create \
  --resource-group meu-grupo \
  --name minha-vm \
  --image Win2019Datacenter \
  --admin-username azureuser \
  --admin-password SenhaForte123!
```

---

### PaaS - Platform as a Service

**O que é?** Você utiliza uma plataforma completa para desenvolver, testar e implantar aplicações. Azure gerencia infraestrutura, SO e middleware.

**Responsabilidades:**
- ❌ Azure gerencia: Datacenter, Hardware, Rede, SO, Middleware
- ✅ Você gerencia: Aplicações, Dados

**Exemplo prático no Azure:**
- **Azure App Service** - Hospedagem de aplicações web, APIs e mobile
- **Azure SQL Database** - Banco de dados gerenciado
- **Azure Functions** - Computação serverless

**Quando usar:**
- Você quer focar no desenvolvimento
- Aplicações web e APIs modernas
- Desenvolvimento rápido com múltiplas plataformas

**Exemplo de uso:**

```bash
# Criar um App Service para hospedar uma aplicação web
az appservice plan create \
  --name meu-plano \
  --resource-group meu-grupo \
  --sku B1

az webapp create \
  --resource-group meu-grupo \
  --plan meu-plano \
  --name minha-app-web
```

---

### SaaS - Software as a Service

**O que é?** Você usa aplicações de software pela internet. O provedor gerencia absolutamente tudo (infraestrutura, SO, middleware, aplicação).

**Responsabilidades:**
- ❌ Azure gerencia: Datacenter, Hardware, Rede, SO, Middleware, Aplicações
- ✅ Você gerencia: Dados, Usuários

**Exemplo prático no Azure:**
- **Microsoft 365** - Office, Teams, SharePoint
- **Dynamics 365** - CRM e ERP
- **Azure DevOps** - CI/CD e Gerenciamento de Projetos

**Quando usar:**
- Você quer uma solução pronta para usar
- Não há necessidade de customização profunda
- Você quer minimizar manutenção

**Exemplo de uso:**

```
Inscrever-se no Microsoft Teams
→ Acessar instantaneamente sem instalar nada
→ Começar a usar
```

---

## Comparação Visual

| Aspecto | IaaS | PaaS | SaaS |
|--------|------|------|------|
| **Gerenciamento** | Você gerencia mais | Gerenciamento compartilhado | Azure gerencia tudo |
| **Flexibilidade** | Máxima | Moderada | Mínima |
| **Custo** | Variável | Moderado | Previsível |
| **Exemplo** | VM do Azure | App Service | Microsoft 365 |
| **Ideal para** | Controle total | Dev rápido | Pronto para usar |

---

## 🚀 Introdução ao Azure

### O que é Microsoft Azure?

Azure é a plataforma de computação em nuvem da Microsoft que oferece mais de 200 serviços para construir, testar e implantar aplicações e serviços através de datacenters globais.

### Principais Serviços:

| Serviço | Tipo | Descrição |
|---------|------|-----------|
| **Virtual Machines** | IaaS | Servidores virtuais sob demanda |
| **App Service** | PaaS | Hospedagem de aplicações web |
| **Functions** | PaaS/Serverless | Executar código sob demanda |
| **SQL Database** | PaaS | Banco de dados relacional gerenciado |
| **Blob Storage** | IaaS | Armazenamento em nuvem |
| **Cosmos DB** | PaaS | Banco de dados NoSQL |
| **Container Instances** | PaaS | Executar containers sem gerenciar servidores |

---

## ⚙️ Configuração do Ambiente

### Pré-requisitos

1. **Conta Microsoft** - Crie gratuitamente em [azure.microsoft.com](https://azure.microsoft.com)
2. **Créditos gratuitos** - Receba $200 em créditos para 30 dias
3. **CLI do Azure** - Interface de linha de comando para gerenciar recursos

### Passo 1: Criar uma Conta no Azure

1. Acesse [portal.azure.com](https://portal.azure.com)
2. Clique em "Criar uma conta gratuita"
3. Preencha seus dados pessoais
4. Adicione uma forma de pagamento (não será cobrado com créditos gratuitos)
5. Confirme sua identidade

### Passo 2: Instalar a CLI do Azure

**Windows (PowerShell):**
```powershell
Invoke-WebRequest -Uri https://aka.ms/installazurecliwindows -OutFile AzureCLI.msi; .\AzureCLI.msi
```

**macOS:**
```bash
brew install azure-cli
```

**Linux (Ubuntu/Debian):**
```bash
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

### Passo 3: Fazer Login

```bash
# Fazer login na sua conta Azure
az login

# Verificar a assinatura ativa
az account show
```

### Passo 4: Criar um Grupo de Recursos

Um grupo de recursos é um container para recursos Azure.

```bash
# Criar um grupo de recursos
az group create \
  --name meu-primeiro-grupo \
  --location eastus
```

---

## 💡 Projetos Práticos

### Projeto 1: Hospedar um Site Estático com PaaS (App Service)

**Objetivo:** Colocar um site estático online usando Azure App Service

**Passo a passo:**

1. Criar um plano de hospedagem:
```bash
az appservice plan create \
  --name meu-plano-app \
  --resource-group meu-primeiro-grupo \
  --sku B1 \
  --is-linux
```

2. Criar a aplicação web:
```bash
az webapp create \
  --resource-group meu-primeiro-grupo \
  --plan meu-plano-app \
  --name meu-site-unico-123
```

3. Fazer deploy de um arquivo:
```bash
# Compactar seus arquivos HTML/CSS/JS
zip -r app.zip .

# Fazer upload
az webapp deployment source config-zip \
  --resource-group meu-primeiro-grupo \
  --name meu-site-unico-123 \
  --src app.zip
```

4. Acessar seu site:
```
https://meu-site-unico-123.azurewebsites.net
```

---

### Projeto 2: Criar uma Máquina Virtual com IaaS

**Objetivo:** Provisionar um servidor Windows completo na nuvem

**Passo a passo:**

1. Criar a máquina virtual:
```bash
az vm create \
  --resource-group meu-primeiro-grupo \
  --name minha-vm-windows \
  --image Win2022Datacenter \
  --admin-username azureadmin \
  --admin-password SenhaSegura@123 \
  --size Standard_B2s
```

2. Abrir a porta RDP (3389):
```bash
az vm open-port \
  --resource-group meu-primeiro-grupo \
  --name minha-vm-windows \
  --port 3389
```

3. Conectar via Remote Desktop:
   - Use a ferramenta Remote Desktop do Windows
   - Host: `<IP-da-VM>`
   - Usuário: `azureadmin`
   - Senha: `SenhaSegura@123`

---

### Projeto 3: Criar um Banco de Dados com PaaS (SQL Database)

**Objetivo:** Configurar um banco de dados SQL gerenciado

**Passo a passo:**

1. Criar um servidor SQL:
```bash
az sql server create \
  --name meu-servidor-sql \
  --resource-group meu-primeiro-grupo \
  --location eastus \
  --admin-user sqladmin \
  --admin-password SenhaSQL@123
```

2. Configurar firewall:
```bash
az sql server firewall-rule create \
  --resource-group meu-primeiro-grupo \
  --server meu-servidor-sql \
  --name permitir-azure \
  --start-ip-address 0.0.0.0 \
  --end-ip-address 0.0.0.0
```

3. Criar um banco de dados:
```bash
az sql db create \
  --resource-group meu-primeiro-grupo \
  --server meu-servidor-sql \
  --name meu-banco-dados \
  --sku Standard
```

4. Conectar via SQL Server Management Studio ou Azure Data Studio

---

### Projeto 4: Aplicação Serverless com Functions

**Objetivo:** Criar uma função que executa código sob demanda

**Passo a passo:**

1. Criar uma conta de armazenamento:
```bash
az storage account create \
  --name meuarmazenamento123 \
  --resource-group meu-primeiro-grupo \
  --location eastus
```

2. Criar um Function App:
```bash
az functionapp create \
  --resource-group meu-primeiro-grupo \
  --consumption-plan-location eastus \
  --runtime python \
  --runtime-version 3.9 \
  --functions-version 4 \
  --name minha-funcao-app
```

3. Fazer deploy de uma função simples (criar arquivo `function_app.py`):
```python
import azure.functions as func

app = func.FunctionApp()

@app.function_name(name="HttpTrigger")
@app.route(route="hello")
def hello(req: func.HttpRequest) -> func.HttpResponse:
    return func.HttpResponse(
        f"Olá! Bem-vindo ao Azure Functions.",
        status_code=200
    )
```

---

## 📋 Resumo Prático

**Começando com Azure:**

| Etapa | O que fazer | Tempo |
|-------|-----------|-------|
| 1 | Criar conta e verificar créditos | 15 min |
| 2 | Instalar Azure CLI | 5 min |
| 3 | Criar primeiro grupo de recursos | 2 min |
| 4 | Fazer deploy de site estático | 10 min |
| 5 | Criar máquina virtual | 15 min |

---

## 🎯 Certificação AZ900

A certificação AZ900 valida seu entendimento fundamental de serviços em nuvem. Tópicos principais:

- ✅ Conceitos de nuvem (IaaS, PaaS, SaaS)
- ✅ Serviços Azure principais
- ✅ Segurança e conformidade
- ✅ Preços e custo-benefício
- ✅ Arquitetura e confiabilidade

**Para se preparar:**
- 📖 [Documentação Azure Learn](https://learn.microsoft.com/pt-br/azure/)
- 📝 [Exam AZ900 - Microsoft](https://learn.microsoft.com/pt-br/certifications/exams/az900)
- 🎓 [Cursos gratuitos no Microsoft Learn](https://learn.microsoft.com)

---

## 📖 Referências e Recursos

### Documentação Oficial
- 🔗 [Microsoft Azure Documentation](https://docs.microsoft.com/azure/)
- 🔗 [Azure Learning Paths](https://learn.microsoft.com/pt-br/azure/)
- 🔗 [Azure Pricing Calculator](https://azure.microsoft.com/pt-br/pricing/calculator/)

### Ferramentas Úteis
- 🛠️ [Azure Portal](https://portal.azure.com)
- 🛠️ [Azure CLI](https://docs.microsoft.com/cli/azure)
- 🛠️ [Azure PowerShell](https://docs.microsoft.com/powershell/azure)
- 🛠️ [Visual Studio Code Azure Extensions](https://code.visualstudio.com/docs/azure/extensions)

### Comunidade
- 💬 [Microsoft Learn Community](https://learn.microsoft.com)
- 💬 [Stack Overflow - Azure Tag](https://stackoverflow.com/questions/tagged/azure)

---

## 🚦 Próximos Passos

1. **Explorar o Portal Azure** - Familiarize-se com a interface
2. **Criar seus projetos** - Use os exemplos práticos deste repositório
3. **Estudar para AZ900** - Aprofunde seus conhecimentos
4. **Documentar seus aprendizados** - Adicione seus projetos aqui
5. **Compartilhar** - Ajude outros a aprender Azure!

---

## 📝 Notas Importantes

⚠️ **Limpar Recursos:** Sempre delete recursos que não usa para evitar cobranças

```bash
# Deletar um grupo de recursos (deleta tudo dentro)
az group delete \
  --name meu-primeiro-grupo \
  --yes --no-wait
```

💡 **Sempre use camadas gratuitas** quando possível

🔒 **Nunca compartilhe credentials** - Use Azure Key Vault para secrets

---

## 📄 Licença

Este repositório é de uso educacional. Sinta-se livre para usar, modificar e compartilhar.

---

**Criado com ❤️ para documentar aprendizados sobre Cloud Computing com Azure**

*Última atualização: 2026-07-01*
