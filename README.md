# 🚨 Threat Intelligence: Campanha de Phishing - Correios (2026)

> **TLP:CLEAR** | Lista de Indicadores de Comprometimento (IOCs) relacionados à campanha de fraude massiva utilizando a marca dos Correios.

## 📌 Sobre a Campanha
Detectada em **Janeiro de 2026**, esta campanha de phishing utiliza uma infraestrutura distribuída para simular rastreamento de encomendas e taxas alfandegárias falsas. O objetivo é a exfiltração de dados pessoais e financeiros das vítimas.

**Detalhes Técnicos:**
- **Vetor:** Engenharia Social via SMS/Email (Smishing/Phishing).
- **Infraestrutura:** Múltiplos domínios gerados algoritmicamente (DGA) ou com padrões de *typosquatting*.
- **Volume:** +30 domínios identificados e ativos até o momento da publicação.

## 📂 Conteúdo do Repositório
- `CorreiosPhishing2026.txt`: Lista plana (raw) contendo apenas os domínios maliciosos (um por linha), pronta para importação em firewalls, SIEMs e DNS Sinkholes.
- `full_ioac.json`: (Opcional) Detalhes enriquecidos (IP, ASN, Data de Detecção).

## ⚙️ Como Utilizar

### 1. Integração Genérica (Linux/Bash)
Você pode consumir a lista via `curl` ou `wget` para alimentar scripts de bloqueio locais:
```bash
curl -s (https://raw.githubusercontent.com/kernelkill/threatfeeds/refs/heads/main/CorreiosPhishing2026)
```

### 🖥️ Integração com Fortinet (FortiGate)

Este repositório pode ser consumido nativamente pelo FortiOS como um *External Threat Feed*. Isso garante que seu firewall bloqueie novos domínios automaticamente assim que o repositório for atualizado.

#### Opção A: Configuração via Interface Gráfica (Recomendado)
1. Acesse o seu FortiGate e navegue até **Security Fabric** > **External Connectors**.
2. Clique em **Create New**.
3. Na seção "Threat Feeds", selecione **Domain Name Threat Feed**.
4. Preencha os campos conforme abaixo:
   - **Name:** `ThreatFeed_Correios_Phishing` (ou outro de sua preferência)
   - **URI:** Cole a URL RAW do arquivo: 
     `(https://raw.githubusercontent.com/kernelkill/threatfeeds/refs/heads/main/CorreiosPhishing2026)`
   - **HTTP Basic Authentication:** `Disable`
   - **Refresh Rate:** `60` minutos (recomendado para campanhas ativas)
   - **Status:** `Enable`
5. Clique em **OK**. O conector deve ficar verde (Up) em alguns instantes.

#### Opção B: Configuração via CLI
Para automação ou configuração rápida via terminal:

```bash
config system external-resource
    edit "ThreatFeed_Correios_Phishing"
        set status enable
        set type domain
        set resource "[https://raw.githubusercontent.com/](https://raw.githubusercontent.com/)[SEU-USUARIO]/[SEU-REPO]/main/domains.txt"
        set refresh-rate 60
    next
end
