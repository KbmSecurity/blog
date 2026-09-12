---
title: "CSRF — Forçando Ações em Sessões Autenticadas"
date: 2026-09-12
description: "Guia prático para identificar, validar e mitigar OWASP A01:2021 Broken Access Control em aplicação web, com foco em evidências reproduzíveis, impacto e recomendações para reteste."
category: web
os: [all]
difficulty: medium
mitre_tactic: TA0001
mitre_technique: T1189
tags: [csrf, owasp, web, burpsuite, devtools]
status: draft
---

## O que é esta técnica?

Aplicações web expõem múltiplas camadas de entrada, sessão e controle de acesso. Durante um pentest, o objetivo é separar comportamento inesperado de uma vulnerabilidade realmente explorável.

Neste artigo o foco é **OWASP A01:2021 Broken Access Control**. A análise segue uma abordagem de pentest: estabelecer o comportamento esperado, formular uma hipótese, alterar apenas um elemento por teste e registrar evidências suficientes para que outro analista consiga reproduzir o achado.

> **MITRE ATT&CK:** `T1189` sob a tática `TA0001`.  
> **Referência complementar:** `CWE-352`.

---

## Lab Setup

Use somente ambientes próprios ou com autorização formal. Para reproduzir os conceitos, prepare uma aplicação vulnerável isolada, executada localmente ou em ambiente de treinamento.

Ferramentas sugeridas:

- Burp Suite
- Browser DevTools

<div class="callout callout-danger">
  <div class="callout-title">☠ USO AUTORIZADO APENAS</div>
  <div class="callout-body">
    Não execute testes contra sistemas de terceiros sem autorização explícita. Os exemplos abaixo usam hosts e dados fictícios.
  </div>
</div>

---

## Step 1 — Estabeleça o comportamento esperado

Antes de testar qualquer hipótese, registre uma requisição legítima e sua resposta. Isso cria uma linha de base para comparação.

```bash
curl -i https://lab.kbm.local/resource
```

Anote:

- método HTTP ou ação executada;
- identidade e perfil utilizados;
- parâmetros enviados;
- status HTTP;
- tamanho e estrutura da resposta;
- headers de segurança relevantes;
- identificadores retornados;
- eventos registrados em log.

O ponto principal é compreender **o que deveria acontecer** antes de tentar provocar um comportamento diferente.

---

## Step 2 — Identifique a superfície de teste

Mapeie entradas controláveis pelo cliente e decisões tomadas no servidor. Dependendo do tema, observe:

- parâmetros de URL e corpo;
- IDs de objetos;
- tokens e claims;
- headers;
- nomes de arquivos;
- destinos de integração;
- configurações cloud;
- contexto, prompts e ferramentas de agentes;
- respostas de serviços externos.

Exemplo de requisição de laboratório:

```http
GET /resource/123 HTTP/1.1
Host: lab.kbm.local
Authorization: Bearer <TOKEN_DE_TESTE>
Accept: application/json
```

<div class="callout callout-tip">
  <div class="callout-title">› TIP</div>
  <div class="callout-body">
    Modifique um único elemento por vez. Isso facilita atribuir a mudança de comportamento à entrada realmente testada.
  </div>
</div>

---

## Step 3 — Valide a hipótese

Uma vulnerabilidade deve ser **reproduzível** e apresentar consequência observável. Faça pelo menos três execuções:

```text
Teste A -> fluxo legítimo / baseline
Teste B -> entrada ou condição modificada
Teste C -> repetição para confirmar consistência
```

Não conclua apenas com base em `200`, `403` ou `500`. Compare o conteúdo, a ação efetivamente realizada e o estado do recurso antes e depois.

### Evidência mínima

```text
Endpoint/Recurso: <recurso testado>
Identidade: <usuário/perfil de laboratório>
Entrada original: <valor>
Entrada modificada: <valor>
Resultado esperado: <comportamento>
Resultado observado: <comportamento>
Impacto: <confidencialidade, integridade ou disponibilidade>
```

---

## Step 4 — Determine o impacto

Ao classificar o achado, avalie:

| Dimensão | Pergunta |
|---|---|
| Confidencialidade | Dados de outro usuário, tenant ou sistema ficaram acessíveis? |
| Integridade | Foi possível alterar estado, permissões ou conteúdo? |
| Disponibilidade | O teste pode consumir recursos ou interromper o serviço? |
| Privilégio | A condição permite obter capacidades adicionais? |
| Escala | O comportamento afeta um registro ou muitos recursos? |
| Pré-requisito | É necessário login, papel específico ou condição rara? |

O impacto técnico deve ser traduzido para o contexto do negócio. Um comportamento interessante sem consequência real pode ser apenas informativo.

---

## Step 5 — Registre e classifique o achado

Para este cenário, use as seguintes referências como ponto de partida:

| Framework | Mapeamento |
|---|---|
| Categoria principal | OWASP A01:2021 Broken Access Control |
| CWE | `CWE-352` |
| MITRE ATT&CK | `T1189` / `TA0001` |

Quando fizer sentido, complemente com OWASP ASVS, WSTG, API Security Top 10, OWASP LLM Top 10, CIS Benchmarks ou CVSS.

<div class="callout callout-info">
  <div class="callout-title">ℹ INFO</div>
  <div class="callout-body">
    O framework ajuda a padronizar o relatório, mas a severidade deve refletir as condições reais observadas no ambiente.
  </div>
</div>

---

## Detection & Mitigation

### Blue Team / Detection

Procure por sinais como:

- sequência incomum de IDs, recursos ou endpoints;
- múltiplas falhas de autorização;
- acessos entre tenants ou perfis;
- padrões anormais de entrada;
- volume inesperado de requisições;
- chamadas a destinos não usuais;
- uso de credenciais ou privilégios fora do padrão;
- eventos sensíveis sem correlação com uma ação legítima.

### Developer / Platform Fixes

Priorize:

1. validação de entrada no servidor;
2. autorização por objeto e por ação;
3. princípio do menor privilégio;
4. redução de dados e permissões expostas;
5. allowlists quando aplicável;
6. rate limiting e quotas;
7. logging estruturado e alertas;
8. testes de segurança automatizados no pipeline;
9. segregação de ambientes e secrets;
10. reteste após a correção.

---

## Reteste

O reteste deve repetir o **mesmo caso de prova** utilizado para confirmar a vulnerabilidade.

```text
[ ] Repetir a requisição original
[ ] Repetir com outro usuário/perfil
[ ] Testar entrada inválida
[ ] Confirmar que não há vazamento ou ação indevida
[ ] Confirmar que o fluxo legítimo continua funcionando
[ ] Verificar geração de logs
```

A correção só deve ser considerada concluída quando o vetor original deixar de produzir o impacto e não houver regressão funcional.

---

## Summary

| Fase | Objetivo |
|---|---|
| Baseline | Entender o fluxo legítimo |
| Mapeamento | Identificar entradas e decisões de segurança |
| Validação | Reproduzir a condição suspeita |
| Impacto | Medir consequência técnica e de negócio |
| Classificação | Mapear frameworks e severidade |
| Mitigação | Corrigir a causa raiz |
| Reteste | Confirmar a correção |

O objetivo de um bom pentest não é apenas obter uma resposta diferente, mas demonstrar de forma segura, reproduzível e tecnicamente defensável **por que aquele comportamento representa risco**.
