# 🧠 Guia de Estudo: Redes Virtuais, DNS e Conectividade no Azure

## 🔹 **Parte 1 – Redes Virtuais e Máquinas Virtuais**

### 1. Criar VNets
```powershell
$RGName = "ContosoResourceGroup"
New-AzResourceGroup -Name $RGName -Location "eastus"

New-AzResourceGroupDeployment `
  -ResourceGroupName $RGName `
  -TemplateFile "azuredeploy.json" `
  -TemplateParameterFile "azuredeploy.parameters.json"
```

### 2. Criar VMs
- **CoreServicesVM**
```powershell
New-AzResourceGroupDeployment `
  -ResourceGroupName $RGName `
  -TemplateFile "CoreServicesVMazuredeploy.json" `
  -TemplateParameterFile "CoreServicesVMazuredeploy.parameters.json"
```

- **ManufacturingVM**
```powershell
New-AzResourceGroupDeployment `
  -ResourceGroupName $RGName `
  -TemplateFile "ManufacturingVMazuredeploy.json" `
  -TemplateParameterFile "ManufacturingVMazuredeploy.parameters.json"
```

### 3. Conectar via RDP
- Baixar arquivo RDP no portal.
- Usuário: `TestUser` + senha definida no deploy.
- Testar IP com `ipconfig`.

---

## 🔹 **Parte 2 – DNS Privado**

### Criar zona DNS
```powershell
az network private-dns zone create \
  --resource-group ContosoResourceGroup \
  --name contoso.local
```

### Vincular VNet
```powershell
az network private-dns link vnet create \
  --resource-group ContosoResourceGroup \
  --zone-name contoso.local \
  --name CoreServicesLink \
  --virtual-network CoreServicesVnet \
  --registration-enabled true
```

---

## 🔹 **Parte 3 – Gateways e Conexões VNet-to-VNet**

### 1. Gateway CoreServicesVnet
- Nome: `CoreServicesVnetGateway`
- Tipo: VPN, SKU: VpnGw1, Sub-rede: `10.20.0.0/27`

### 2. Gateway ManufacturingVnet
- Nome: `ManufacturingVnetGateway`
- Tipo: VPN, SKU: VpnGw1, Sub-rede: `/27`

### 3. Conexões
- **CoreServicesGW-to-ManufacturingGW**
- **ManufacturingGW-to-CoreServicesGW**
- Tipo: VNet-to-VNet, PSK: `abc123`, IKEv2

### 4. Testar Conexão
```powershell
Test-NetConnection 10.20.20.4 -Port 3389
```
- Antes: `TcpTestSucceeded : False`
- Depois da configuração: `TcpTestSucceeded : True ✅`

---

## 🔹 **Parte 4 – Rede Local Simulada**

### Criar VNet Azure-VNet-1
```bash
az network vnet create --resource-group "myResourceGroupName" \
--name Azure-VNet-1 --address-prefixes 10.0.0.0/16 \
--subnet-name Services --subnet-prefixes 10.0.0.0/24
```

### Adicionar GatewaySubnet
```bash
az network vnet subnet create --resource-group "myResourceGroupName" \
--vnet-name Azure-VNet-1 --address-prefixes 10.0.255.0/27 --name GatewaySubnet
```

### Criar Local Gateway
```bash
az network local-gateway create --resource-group "myResourceGroupName" \
--gateway-ip-address 94.0.252.160 --name LNG-HQ-Network \
--local-address-prefixes 10.1.0.0/16
```

### Criar HQ-Network
```bash
az network vnet create --resource-group "myResourceGroupName" \
--name HQ-Network --address-prefixes 172.16.0.0/16 \
--subnet-name Applications --subnet-prefixes 172.16.0.0/24
```

---

## 🔹 **Parte 5 – BGP (Border Gateway Protocol)**

Checklist:
- Criar número de sistema autônomo (ASN).
- Usar SKU ≥ VpnGw1.
- Configurar ASN e endereço par no Gateway Local.
- Habilitar BGP na conexão.

---

## 🔹 **Parte 6 – Virtual WAN**

### 1. Criar Virtual WAN
- Nome: `ContosoVirtualWAN`
- Tipo: Standard
- Região: West US

### 2. Criar Hub
- Nome: `ContosoVirtualWANHub-WestUS`
- Endereço: `10.60.0.0/24`
- Gateway VPN: Sim, 2 unidades

### 3. Conectar VNet ao Hub
- Nome: `ContosoVirtualWAN-to-ResearchVNet`

### 4. Limpar Recursos
```powershell
Remove-AzResourceGroup -Name 'ContosoResourceGroup' -Force -AsJob
```

---

## 🔹 **Parte 7 – Conceitos Importantes**

### Topologia Hub-and-Spoke
- Hub = ponto central de conectividade.
- Spokes = VNets conectadas ao hub.
- Suporte a emparelhamento regional e global.

### Azure Virtual WAN
- Estrutura unificada de rede, segurança e roteamento.
- Conecta VNets, filiais, usuários remotos.
- Benefícios: escala, desempenho, conectividade any-to-any, firewall integrado.

### Azure ExpressRoute
- Conexão privada dedicada (não passa pela Internet).
- SLA 99,95% de disponibilidade.
- Modelos: ponto a ponto, colocation, IPVPN, direto.
- Usado para cargas críticas (baixa latência, alta largura de banda, segurança).

---

✅ **Resumo Final:**  
- **VNets + VMs** → base da infraestrutura.  
- **DNS Privado** → resolução interna de nomes.  
- **Gateways + VNet-to-VNet** → comunicação entre redes.  
- **Virtual WAN** → gerenciamento centralizado e global.  
- **ExpressRoute** → conexão privada de alta performance.  

---

## ☁️ Preparar o Cloud Shell
1. Entrar no **Azure Portal** com as credenciais.  
2. No topo, clicar no ícone **Cloud Shell**.  
3. Escolher **PowerShell**.  
4. Montar Storage Account:  
   - Selecionar sua assinatura.  
   - Criar Storage Account:  
     - Resource Group: usar existente (exceto `NetworkWatcherRG`).  
     - Storage account: `cloudshell57523986`.  
     - File share: `shellstorage`.  
     - Região: a mais próxima.  
5. Após inicializar, sair do shell.

---

## 🌐 M03-Unit 4: Configurar ExpressRoute Gateway
### Cenário
- Conectar rede local (on-premises) com Azure via **ExpressRoute**.  
- O **Virtual Network Gateway** troca rotas IP e direciona tráfego.  
- Tempo estimado: ~60 min (45 min só de deploy).

### Tipos de Gateway
- **VPN Gateway**: tráfego criptografado pela Internet pública (Site-to-Site, Point-to-Site, VNet-to-VNet).  
- **ExpressRoute Gateway**: tráfego privado via conexão dedicada.  
- Cada VNet pode ter **1 gateway por tipo**.

---

## 🛠️ Exercício
### **Task 1: Criar VNet e Gateway Subnet**
1. Procurar **Virtual networks** → **+Create**.  
2. Configurações:  
   - Nome: `CoreServicesVNet`  
   - Resource Group: `ContosoResourceGrouplod57523986`  
   - Localização: `East US`  
3. IP Address Space: `10.20.0.0/16`.  
4. Adicionar Subnet:  
   - Propósito: **Virtual Network Gateway**  
   - Endereço: `10.20.0.0/27`  
5. Validar → **Create**.

---

### **Task 2: Criar Virtual Network Gateway**
1. Procurar **Virtual network gateways** → **+Create**.  
2. Configurações:  
   - Resource Group: `ContosoResourceGrouplod57523986`  
   - Nome: `CoreServicesVnetGateway`  
   - Região: `East US`  
   - Tipo: **ExpressRoute**  
   - SKU: **Standard**  
   - VNet: `CoreServicesVNet`  
   - Subnet: `GatewaySubnet`  
3. Validar → **Create**.  
4. Deploy demora até **45 min**.

---

## 📚 Aprendizado extra com Copilot
- Diferença entre **ExpressRoute** e **Virtual WAN**.  
- Comparar **Provider Model vs ExpressRoute Direct**.  
- Criar tabela com SKUs (Local, Standard, Premium) e recursos.

---

## 🎓 Treinamentos recomendados
- **Introdução ao Azure ExpressRoute**.  
- **Design e implementação do ExpressRoute** (inclui Global Reach e FastPath).

---

## ✅ Principais conclusões
- **ExpressRoute** conecta redes locais diretamente ao Azure/M365 via linha dedicada.  
- **Alta disponibilidade**: 99,95% garantida.  
- **Conexões possíveis**:  
  - CloudExchange Co-location  
  - Point-to-point Ethernet  
  - Any-to-any (IPVPN)  
  - ExpressRoute Direct  
- **SKUs** definem recursos: Local, Standard, Premium.

---

## 📊 SKUs do Azure ExpressRoute

| **SKU**      | **Escopo de Conexão** | **Recursos principais** | **Limitações** |
|--------------|------------------------|--------------------------|----------------|
| **Local**    | Apenas **uma região** do Azure (ex.: East US) | - Conexão privada dedicada<br>- Alta disponibilidade (99,95%) | - Não permite acesso a outras regiões<br>- Sem suporte a Global Reach |
| **Standard** | **Todas as regiões** dentro de um mesmo continente | - Conexão privada dedicada<br>- Acesso a múltiplas regiões do mesmo continente<br>- Suporte a Microsoft 365 | - Não conecta entre continentes |
| **Premium**  | **Global** (qualquer região do Azure no mundo) | - Conexão privada dedicada<br>- Acesso global a todas as regiões<br>- Suporte a Global Reach (interconexão entre ExpressRoute circuits)<br>- Maior número de rotas BGP suportadas | - Custo mais elevado |

---

## 🎯 Resumindo
- **Local** → uso restrito a uma região.  
- **Standard** → cobre todas as regiões do mesmo continente.  
- **Premium** → acesso global, mais recursos e flexibilidade.  

---

## 🌐 M03-Unit 5: Provisionar um ExpressRoute Circuit
### Cenário
- Criar um **ExpressRoute circuit** usando o **Azure Portal** e o modelo de implantação **Azure Resource Manager**.  
- Tempo estimado: **15 minutos**.

---

## 🛠️ Exercício
### **Task 1: Criar e provisionar o circuito**
1. Entrar no [Azure Portal](https://portal.azure.com).  
2. Procurar por **ExpressRoute circuits** → **+Create**.  
3. Configurações:  
   - Resource Group: `ExpressRouteResourceGroup`  
   - Resiliency: **Standard Resiliency**  
   - Região: `East US 2`  
   - Nome: `TestERCircuit57523986`  
   - Peering Location: `Seattle`  
   - Provider: `Equinix`  
   - Bandwidth: `50 Mbps`  
   - SKU Tier: **Standard**  
   - Billing Model: **Metered**  
4. Validar → **Create**.  

📌 **Notas importantes**:  
- **Port type**: define se conecta via provedor ou direto à rede global da Microsoft.  
- **Peering Location**: local físico da conexão com Microsoft (não confundir com “Location” do recurso).  
- **SKU**: Local, Standard ou Premium. Não é possível mudar de Standard/Premium para Local.  
- **Billing**: pode mudar de Metered → Unlimited, mas não o contrário.  

---

### **Task 2: Recuperar a Service Key**
1. Ir em **All services > Networking > ExpressRoute circuits**.  
2. Selecionar o circuito criado.  
3. A página mostra:  
   - **Service Key** → necessária para o provedor concluir a ativação.  
   - **Provider status** (lado do provedor).  
   - **Circuit status** (lado Microsoft).  

📌 Estados possíveis:  
- Inicial: Provider = *Not provisioned*, Circuit = *Enabled*.  
- Durante ativação: Provider = *Provisioning*, Circuit = *Enabled*.  
- Pronto para uso: Provider = *Provisioned*, Circuit = *Enabled*.  

---

### **Task 3: Deprovisionar o circuito**
- Se o circuito estiver em **Provisioning/Provisioned**, é necessário pedir ao **provedor** para desativar.  
- Microsoft continua reservando recursos e cobrando até o provedor concluir.  
- Antes de deletar: **desvincular todas as VNets** do circuito.  
- Quando Provider status = *Not provisioned*, pode deletar o circuito → cobrança é encerrada.  

---

## 🧹 Limpeza de recursos
- No Azure Portal, abrir **Cloud Shell (PowerShell)**.  
- Executar:  
```powershell
Remove-AzResourceGroup -Name 'ContosoResourceGrouplod57523986' -Force -AsJob
Remove-AzResourceGroup -Name 'ExpressRouteResourceGrouplod57523986' -Force -AsJob
```
- O comando é assíncrono, pode levar alguns minutos para remover os grupos.

---

## 📚 Aprendizado extra com Copilot
- **Perguntas sugeridas**:  
  - Quais provedores estão disponíveis para ExpressRoute?  
  - Quais problemas de configuração são mais comuns e como resolvê-los?  

---

## ✅ Conclusões principais
- O **ExpressRoute circuit** conecta sua rede local ao Azure via provedor parceiro.  
- A **Service Key** é essencial para ativação pelo provedor.  
- Estados de circuito ajudam a monitorar ativação: *Not provisioned → Provisioning → Provisioned*.  
- É preciso **desvincular VNets** antes de deletar o circuito.  
- Limpar recursos evita cobranças inesperadas.  

---
