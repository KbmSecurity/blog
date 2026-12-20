---
title: "Buckets S3 Mal Configurados — Auditoria e Hardening de Armazenamento na AWS"
date: 2026-12-20
description: "Como identificar buckets Amazon S3 com permissões públicas ou excessivas durante uma avaliação autorizada e, principalmente, como corrigir a exposição com políticas, Block Public Access e boas práticas de IAM."
category: cloud
os: [all]
difficulty: medium
mitre_tactic: TA0009
mitre_technique: T1530
tags: [aws, s3, cloud, misconfiguration, iam, hardening, blue-team]
status: published
lang: pt
readingTime: 11
---

<div class="callout callout-danger">
  <div class="callout-title">☠ APENAS PARA USO AUTORIZADO</div>
  <div class="callout-body">
    As técnicas abaixo só devem ser executadas contra contas e buckets da sua própria organização ou com autorização formal por escrito. Enumerar ou acessar armazenamento de terceiros sem permissão é crime. Todos os nomes, IDs e dados neste artigo são fictícios (sufixo EXEMPLO) e os exemplos usam contas de laboratório.
  </div>
</div>

## O que é uma configuração incorreta de S3?

O **Amazon S3** é o serviço de armazenamento de objetos mais usado da AWS, e também uma das principais fontes de vazamento de dados em nuvem. O problema quase nunca é uma falha no S3 em si: é configuração. Buckets criados com ACLs públicas, políticas permissivas (`"Principal": "*"`) ou com o *Block Public Access* desligado acabam expondo dados que deveriam ser privados.

Do ponto de vista do MITRE ATT&CK, o acesso a esses dados corresponde a `T1530 — Data from Cloud Storage`, dentro da tática de Coleta (`TA0009`). O objetivo deste artigo é mostrar como um avaliador autorizado identifica essa exposição e, sobretudo, como o time de defesa a elimina.

## Lab Setup

Monte um ambiente isolado na sua própria conta de laboratório. Nunca aponte as ferramentas para recursos que não são seus.

- Uma conta AWS de teste (sandbox), fora de produção.
- AWS CLI v2 configurada com um perfil de laboratório.
- Dois buckets de exemplo: um propositalmente mal configurado e um endurecido, para comparar.

```bash
# Perfil de laboratório isolado
aws configure --profile lab-exemplo

# Cria os buckets de teste
aws s3api create-bucket --bucket empresa-exemplo-publico --profile lab-exemplo
aws s3api create-bucket --bucket empresa-exemplo-seguro  --profile lab-exemplo
```

## Passo 1 — Verificar o Block Public Access

O *Block Public Access* (BPA) é a primeira linha de defesa. Quando ativo em todos os quatro flags, ele neutraliza ACLs e políticas públicas, mesmo que alguém as configure por engano.

```bash
# Consulta o estado do BPA de um bucket
aws s3api get-public-access-block \
  --bucket empresa-exemplo-publico \
  --profile lab-exemplo
```

Se a resposta vier com `NoSuchPublicAccessBlockConfiguration` ou com flags em `false`, o bucket está potencialmente exposto. Um bucket endurecido retorna os quatro campos em `true`:

```json
{
  "PublicAccessBlockConfiguration": {
    "BlockPublicAcls": true,
    "IgnorePublicAcls": true,
    "BlockPublicPolicy": true,
    "RestrictPublicBuckets": true
  }
}
```

## Passo 2 — Inspecionar ACLs e políticas

A exposição costuma estar na ACL do bucket ou na *bucket policy*. Durante uma auditoria, examine os dois.

```bash
# ACL — procure por grupos "AllUsers" ou "AuthenticatedUsers"
aws s3api get-bucket-acl \
  --bucket empresa-exemplo-publico \
  --profile lab-exemplo

# Política — procure por "Principal": "*" sem condições
aws s3api get-bucket-policy \
  --bucket empresa-exemplo-publico \
  --profile lab-exemplo \
  --query Policy --output text | python3 -m json.tool
```

Uma política perigosa tem esta cara (exemplo didático de **como NÃO fazer**):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::empresa-exemplo-publico/*"
  }]
}
```

O `"Principal": "*"` combinado com `s3:GetObject` e sem bloco `Condition` significa leitura anônima de qualquer objeto do bucket.

## Passo 3 — Enumeração autorizada da superfície

Em uma avaliação da sua própria organização, vale mapear quais buckets respondem publicamente para priorizar a correção. Ferramentas públicas ajudam nesse inventário.

```bash
# Lista todos os buckets da conta e checa o BPA de cada um
for b in $(aws s3api list-buckets --query 'Buckets[].Name' \
  --output text --profile lab-exemplo); do
  echo "== $b =="
  aws s3api get-public-access-block --bucket "$b" \
    --profile lab-exemplo 2>/dev/null \
    || echo "  [!] SEM Block Public Access configurado"
done
```

Para checagem de reputação/exposição externa de buckets próprios, a comunidade usa utilitários como `s3scanner` ou o `scout suite`, sempre apontados apenas para ativos autorizados:

```bash
# Auditoria de postura da própria conta (somente recursos seus)
scout suite aws --profile lab-exemplo
```

## Passo 4 — Confirmar o impacto com segurança

Para documentar o achado sem tocar em dados sensíveis, suba um objeto *canário* (fictício) no bucket de laboratório e confirme a leitura anônima.

```bash
# Objeto canário, conteúdo claramente fictício
echo "CANARIO-EXEMPLO-NAO-SENSIVEL" > canario.txt
aws s3 cp canario.txt s3://empresa-exemplo-publico/ --profile lab-exemplo

# Leitura anônima (sem credenciais) — prova a exposição
curl -s https://empresa-exemplo-publico.s3.amazonaws.com/canario.txt
# Saída esperada no bucket exposto: CANARIO-EXEMPLO-NAO-SENSIVEL
```

Registre a evidência (requisição, resposta, horário) suficiente para outro analista reproduzir — e nada além disso.

<div class="callout callout-info">
  <div class="callout-title">ℹ INFO</div>
  <div class="callout-body">
    Nunca baixe em massa o conteúdo de um bucket para "provar" a falha. Um único objeto canário fictício já demonstra a exposição sem expor dados reais de clientes ou da KBM.
  </div>
</div>

## Detecção & Mitigação

Visão blue team — como identificar e fechar a exposição.

| Indicador / Sinal | Fonte | Correção |
|---|---|---|
| Bucket sem Block Public Access | AWS Config regra `s3-bucket-level-public-access-prohibited` | Ativar BPA nos 4 flags |
| Política com `Principal: *` | IAM Access Analyzer | Remover acesso anônimo, usar princípios nomeados |
| ACL com `AllUsers` | AWS Config `s3-bucket-public-read-prohibited` | Desabilitar ACLs (Object Ownership = Bucket owner enforced) |
| Acesso anônimo em volume | CloudTrail + S3 server access logs | Investigar origem, rotacionar dados se vazados |
| Objetos sem criptografia | AWS Config `s3-default-encryption-kms` | Forçar SSE-KMS por política |

Correções essenciais, em ordem de prioridade:

```bash
# 1) Ligar o Block Public Access (conta inteira é ainda melhor)
aws s3api put-public-access-block \
  --bucket empresa-exemplo-publico \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true \
  --profile lab-exemplo

# 2) Desabilitar ACLs (modelo moderno baseado só em políticas)
aws s3api put-bucket-ownership-controls \
  --bucket empresa-exemplo-publico \
  --ownership-controls 'Rules=[{ObjectOwnership=BucketOwnerEnforced}]' \
  --profile lab-exemplo

# 3) Remover política pública
aws s3api delete-bucket-policy \
  --bucket empresa-exemplo-publico --profile lab-exemplo
```

Boas práticas adicionais: habilitar o **Block Public Access na conta inteira** (não só por bucket), ativar o **IAM Access Analyzer**, exigir **criptografia padrão (SSE-KMS)**, habilitar **versionamento + MFA Delete** em dados críticos e centralizar **CloudTrail + S3 access logs** para auditoria contínua.

## Resumo

| Fase | Objetivo |
|---|---|
| Inventário | Listar buckets e estado do Block Public Access |
| Inspeção | Revisar ACLs e bucket policies |
| Validação | Confirmar exposição com objeto canário fictício |
| Impacto | Medir o que seria acessível anonimamente |
| Mitigação | BPA, ownership enforced, políticas nomeadas, criptografia |
| Reteste | Confirmar que a leitura anônima falha |

A grande maioria dos vazamentos de S3 vem de configuração, não de exploração sofisticada. Tratar postura de nuvem como código auditável — com AWS Config, Access Analyzer e revisão contínua — elimina a classe inteira de problema antes que ela vire incidente.

<div class="callout callout-danger">
  <div class="callout-title">☠ Aviso Legal</div>
  <div class="callout-body">
    Este material é educacional e defensivo. Enumerar, acessar ou copiar dados de buckets que não pertencem a você, sem autorização formal, é ilegal na maioria das jurisdições. Use apenas em ambientes próprios ou em engajamentos de segurança com contrato e escopo definidos.
  </div>
</div>
