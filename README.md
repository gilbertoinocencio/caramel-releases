# 🐾 Caramel — Releases

Este repositório hospeda **apenas os instaladores** do app desktop Caramel.
Não há código-fonte aqui.

**Caramel** é um assistente brasileiro de orquestração multi-modelo: ele
escolhe, a cada pedido, qual modelo de IA responde — e mostra qual foi, por
que e quanto custou.

## Baixar

A versão mais recente está sempre em **[Releases](../../releases/latest)**.

| Arquivo | Para quê |
|---|---|
| `Caramel-<versão>-setup.exe` | Instalador do Windows — é este que você quer |
| `latest.yml` | Metadados de atualização automática (o app usa sozinho) |
| `.blockmap` | Usado para baixar só o que mudou entre versões |

Depois de instalado, o app verifica novas versões sozinho e avisa quando
houver uma — você decide quando baixar e quando reiniciar para instalar.

## Por que um repositório separado

O código-fonte do Caramel é privado. O verificador de atualizações consulta a
API pública do GitHub sem autenticação, então os instaladores precisam ficar
em um repositório público para o app conseguir encontrá-los.

Ser público significa que qualquer pessoa pode **baixar** — não que possa
publicar. Somente quem tem permissão de escrita cria Releases aqui, e o app
confere o hash SHA512 de cada arquivo baixado antes de instalar: um binário
adulterado é recusado automaticamente.

## Sobre o aviso do Windows

Os instaladores ainda não são assinados com certificado de código, então o
Windows SmartScreen pode exibir um aviso na primeira execução. Para
prosseguir: **Mais informações → Executar assim mesmo**.

Confira sempre que está baixando da página de Releases **deste** repositório.

## Problemas

Encontrou um bug ou algo não instalou? Abra uma
**[issue](../../issues)** descrevendo o que aconteceu, sua versão do Windows
e a versão do Caramel (aparece em Ajustes).
