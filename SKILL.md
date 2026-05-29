---
name: inter-cobranca-automatica
description: Configura automação completa de cobrança para empresas que usam o Banco Inter como banco principal. Gera boleto com PIX embutido via Inter API, recebe notificação de pagamento via webhook e emite NFS-e automaticamente no portal nacional (nfse.gov.br). Usar quando o usuário pede para automatizar cobrança, integrar com Inter API, gerar boletos automáticos, ou automatizar emissão de nota fiscal após pagamento.
metadata:
  version: 1.0.0
---

# Inter — Cobrança Automatizada

Configura um sistema completo de automação financeira para empresas que usam o Banco Inter:

1. Gera boleto com PIX embutido por cliente
2. Recebe notificação de pagamento via webhook HTTPS
3. Emite NFS-e automaticamente no portal nfse.gov.br

## Pré-requisitos

Antes de começar, confirme com o usuário:

- [ ] Conta PJ no Banco Inter (Conta Digital PJ, MEI ou Empresas)
- [ ] Servidor com IP público (Oracle Cloud, DigitalOcean, AWS etc.) com Node.js
- [ ] Domínio próprio (para o endpoint HTTPS do webhook)
- [ ] Acesso ao portal de NFS-e da prefeitura (via nfse.gov.br ou portal próprio)
- [ ] CNPJ da empresa e senha do portal NFS-e

---

## Etapa 1 — Infraestrutura HTTPS

O webhook do Inter exige HTTPS. Configure nginx + Let's Encrypt no servidor.

### 1.1 Criar subdomínio

Crie um registro DNS tipo A apontando para o IP do servidor:
- Subdomínio sugerido: `api.<dominio>.com`
- TTL: 300

### 1.2 Instalar nginx e certbot

```bash
sudo apt update && sudo apt install -y nginx certbot python3-certbot-nginx
```

### 1.3 Configurar nginx

Criar `/etc/nginx/sites-available/api.<dominio>.com`:

```nginx
server {
    listen 80;
    server_name api.<dominio>.com;
    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/api.<dominio>.com /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d api.<dominio>.com
```

### 1.4 Liberar portas no firewall

Se for Oracle Cloud, liberar ingress TCP 80 e 443 na Security List do VCN.  
Se for iptables: `sudo iptables -I INPUT -p tcp --dport 443 -j ACCEPT`

Testar: `curl https://api.<dominio>.com/health` deve retornar algo.

---

## Etapa 2 — Integração Inter API

### 2.1 Criar integração no Inter Empresas

1. Acesse `https://contadigital.inter.co` (login via QR code no Super App)
2. Vá em **Área do Desenvolvedor → Minhas Integrações → Nova integração**
3. Preencha nome (ex: "Cobrança Automatizada") e selecione os escopos:
   - **API Cobrança**: Emitir e cancelar cobrança + Consultar cobranças
   - **API Pix**: Cobranças Pix (webhooks) + Consultar cobranças Pix
4. Confirme via SMS/token e aguarde aprovação (geralmente imediata)

### 2.2 Baixar certificados mTLS

Na tela de detalhes da integração:
1. Clique em **Baixar certificado**
2. O arquivo `Inter_API-Chave_e_Certificado.zip` contém dois arquivos:
   - `Inter API_Certificado.crt` → renomear para `inter-cert.crt`
   - `Inter API_Chave.key` → renomear para `inter-key.key`
3. Anote o **Client ID** e o **Client Secret** exibidos na tela

> ⚠️ A chave privada só pode ser baixada uma vez. Se perder, crie uma nova integração.

### 2.3 Baixar CA do webhook (opcional)

Para validar assinatura HMAC dos webhooks recebidos:
- Baixe o **Certificado Webhook** (arquivo `ca.crt`)
- Renomear para `inter-ca.crt`

### 2.4 Copiar arquivos para o servidor

```bash
scp inter-cert.crt inter-key.key inter-ca.crt usuario@ip-servidor:~/projeto/nfse/
```

---

## Etapa 3 — Configuração

Criar `config.json` no servidor:

```json
{
  "portal": {
    "cnpj": "XX.XXX.XXX/0001-XX",
    "senha": "SENHA_DO_PORTAL_NFSE"
  },
  "servico": {
    "ctn_busca": "publicidade",
    "ctn_opcao": "17.06.01",
    "descricao_padrao": "Serviços prestados conforme contrato"
  },
  "notificacao": {
    "numero_whatsapp": "5531XXXXXXXXX"
  },
  "inter": {
    "client_id": "COLE_O_CLIENT_ID_AQUI",
    "client_secret": "COLE_O_CLIENT_SECRET_AQUI",
    "cert_path": "/caminho/para/inter-cert.crt",
    "key_path": "/caminho/para/inter-key.key",
    "webhook_secret": ""
  }
}
```

O campo `ctn_opcao` é o código do serviço no portal NFS-e. Exemplos comuns:
- `17.06.01` — publicidade e propaganda
- `10.05` — agência de publicidade
- `1.07` — suporte técnico em informática
- Verificar lista completa em nfse.gov.br conforme CNAE da empresa

Criar `clientes.json`:

```json
{
  "00000000000000": {
    "razao_social": "Nome do Cliente Ltda",
    "email": "financeiro@cliente.com",
    "cep": "00000000",
    "cidade": "São Paulo",
    "uf": "SP",
    "descricao_servico": "Serviço mensal conforme contrato"
  }
}
```

---

## Etapa 4 — Instalar código

### 4.1 Instalar dependências

```bash
npm install playwright
npx playwright install chromium
```

### 4.2 Arquivos necessários

O sistema usa quatro arquivos Node.js principais:

**`gerar-boleto.js`** — Gera boleto + PIX via Inter API Cobrança v3

Pontos críticos:
- Usa mTLS (`inter-cert.crt` + `inter-key.key`) em todas as chamadas
- OAuth2 com cache de token em `.inter-token.json` (válido 1h)
- API é assíncrona: POST retorna `codigoSolicitacao`; GET em `/{codigoSolicitacao}` retorna `{ cobranca, boleto, pix }`
- `seuNumero` máximo 15 caracteres — usar `K${Date.now().toString().slice(-14)}`
- Valor mínimo: R$ 2,50
- Vencimento padrão: D+5

```javascript
// Estrutura do agente mTLS (obrigatório):
function criarAgente() {
  return new https.Agent({
    cert: fs.readFileSync(CERT_FILE),
    key:  fs.readFileSync(KEY_FILE),
    rejectUnauthorized: true,
  });
}

// Resposta do GET /{codigoSolicitacao}:
// { cobranca: {...}, boleto: { nossoNumero, codigoBarras, linhaDigitavel }, pix: { txid, pixCopiaECola } }
```

**`webhook-server.js`** — Servidor HTTP na porta 8080

Endpoints:
- `GET /health` — health check
- `POST /webhook/inter-pix` — recebe notificação de pagamento Inter
- `POST /emitir-manual` — emissão manual de NFS-e via API interna

Ao receber pagamento confirmado:
1. Identificar cliente pelo CNPJ do pagador em `clientes.json`
2. Chamar `emitirNFSe()` automaticamente
3. Notificar via WhatsApp (opcional)

**`emitir-nfse.js`** — Automação Playwright no portal nfse.gov.br

Pontos críticos:
- Município e CTN usam widgets Select2 com AJAX (não são `<select>` nativos)
- Radio buttons de localização do tomador têm `disabled` no HTML — usar `page.evaluate()` para ativar
- Salvar `session.json` entre execuções para reaproveitar login
- Screenshots de erro salvos em `erros/` para diagnóstico

**`emitir-manual.js`** — CLI para emissão manual

```bash
node emitir-manual.js <cnpj> <valor> [descricao]
```

### 4.3 Registrar webhook no Inter

```bash
node gerar-boleto.js --webhook https://api.<dominio>.com/webhook/inter-pix
```

---

## Etapa 5 — Testar

```bash
# Adicionar cliente de teste temporário ao clientes.json
# (use o CNPJ da própria empresa para testar)

node gerar-boleto.js <cnpj> 2.50 "Teste de integração"
```

Verificar se retorna:
- `nossoNumero` — número do boleto no Inter
- `linhaDigitavel` — para pagamento
- `pixCopiaECola` — chave PIX
- `vencimento` — data de vencimento

Testar health check do webhook:
```bash
curl https://api.<dominio>.com/health
```

---

## Troubleshooting

### OAuth retorna HTTP 400 com corpo vazio
- **Causa**: Certificados mTLS ausentes ou incorretos
- **Verificar**: `ls -la inter-cert.crt inter-key.key` no servidor
- **Solução**: Baixar novo ZIP de certificados na integração do Inter Empresas

### TLS error (curl exit code 35) ao testar com cert inválido
- **Causa**: Inter rejeita certificados não emitidos por eles
- **Solução**: Usar somente o cert+key do ZIP baixado do Inter Empresas

### Boleto criado mas campos `undefined`
- **Causa**: API retorna apenas `codigoSolicitacao` (assíncrona)
- **Solução**: Fazer GET em `/{codigoSolicitacao}` após 2s para obter `boleto` e `pix`

### NFS-e: Select2 não encontra opção de CTN
- **Causa**: Município não selecionado antes do CTN (dependência AJAX)
- **Solução**: Selecionar município primeiro, aguardar 800ms, depois selecionar CTN

### Login NFS-e falha
- **Causa**: Sessão expirada ou CNPJ/senha incorretos
- **Solução**: Deletar `session.json` e deixar relogar; verificar credenciais em `config.json`

---

## Referências

- Inter API Cobrança v3: `https://developers.inter.co/references/cobranca-v3`
- Autenticação OAuth: `https://developers.inter.co/references/token`
- Portal NFS-e Nacional: `https://www.nfse.gov.br/EmissorNacional`
