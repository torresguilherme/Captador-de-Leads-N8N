# 🚀 Captador de Leads com n8n + Apify

Workflow do [n8n](https://n8n.io) que gera listas de leads a partir do **Google Maps**. Você informa um **nicho** (ex.: arquiteto, clínica de estética) e uma **localização** (ex.: São Paulo) em um formulário; o fluxo busca as empresas com a Apify e grava os resultados em uma planilha do **Google Sheets**.

Ideal para equipes de marketing e vendas que querem montar listas de prospecção sem trabalho manual.

<img width="1478" height="538" alt="Visão geral do workflow" src="https://github.com/user-attachments/assets/e7c81c55-7acd-4e86-8ae0-2f840a452b0c" />

## ⚙️ Como o fluxo funciona

| # | Nó | Tipo | O que faz |
|---|---|---|---|
| 1 | **On form submission** | Form Trigger | Formulário "Captador de Leads" com os campos **Nicho** e **Localização** |
| 2 | **Dados** | Set | Prepara `niche`, `city` e a aba da planilha onde os dados serão gravados |
| 3 | **Buscar Apify** | HTTP Request | Executa o actor [`compass/google-maps-extractor`](https://apify.com/compass/google-maps-extractor) e recebe até 30 empresas por busca |
| 4 | **Edit Fields** | Set | Organiza cada resultado em: Hora da Busca, Nome, Categoria, Local, Bairro, Telefone e Url |
| 5 | **Gravar** | Google Sheets | Adiciona uma linha por empresa na planilha |

<img width="710" height="946" alt="Formulário do captador" src="https://github.com/user-attachments/assets/2bd8207f-0f24-435e-935b-5e903edba420" />

## 🔧 Pré-requisitos

- Uma instância do n8n (n8n Cloud ou auto-hospedada)
- Uma conta na [Apify](https://apify.com) com token de API
- Uma conta Google com credencial do Google Sheets configurada no n8n

## 🚀 Como usar

1. **Importe o workflow:** no n8n, vá em *Workflows → Import from File* e selecione [`Captador de leads.json`](./Captador%20de%20leads.json).
2. **Configure a Apify:** no nó **Buscar Apify**, troque `SUA_CHAVE_APIFY` na URL pelo seu token (ou use uma credencial *Query Auth* do n8n, o que é mais seguro).
3. **Configure o Google Sheets:** no nó **Gravar**, selecione sua credencial, a planilha e a aba. A planilha precisa das colunas `Hora da Busca`, `Nome`, `Categoria`, `Local`, `Bairro`, `Telefone` e `Url`.
4. **Ative o workflow** e abra a URL do formulário gerada pelo primeiro nó.

<img width="1896" height="534" alt="Resultado na planilha" src="https://github.com/user-attachments/assets/e827f714-11e3-4516-a0fa-10bdecf4b855" />

## 🔒 Segurança

Nunca publique o workflow com tokens reais. Antes de exportar, remova as chaves das URLs e prefira guardar segredos nas **Credentials** do n8n.
