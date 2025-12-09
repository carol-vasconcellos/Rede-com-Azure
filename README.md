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

