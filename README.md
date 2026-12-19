<p align="center">
  <img src="docs/media/capa.jpg" alt="FechaCaixa: o caixa de todas as lojas, do celular ao painel" width="100%">
</p>

<div align="center">

# FechaCaixa

**O fechamento de caixa das lojas de uma empresa — lançado no celular, conferido no painel.**

A loja fecha o turno pelo celular, sem login. A gerência vê quanto cada loja
fez, o que falta lançar, para onde foi o dinheiro, e corrige o que veio errado.

[![Backend](https://img.shields.io/badge/backend-Django%20%2B%20DRF-092E20?style=flat-square&logo=django)](https://github.com/znt10/FechaCaixa-back)
[![Frontend](https://img.shields.io/badge/frontend-Next.js%2016-000000?style=flat-square&logo=nextdotjs)](https://github.com/znt10/FechaCaixa-front)
[![PWA](https://img.shields.io/badge/formul%C3%A1rio-PWA-5A0FC8?style=flat-square&logo=pwa)](#o-formulário-da-loja)
[![NF-e](https://img.shields.io/badge/notas-NF--e%20XML-0B7285?style=flat-square)](#notas-fiscais)
[![License](https://img.shields.io/badge/licen%C3%A7a-MIT-blue?style=flat-square)](#licença)

[Ver funcionando](#veja-funcionando) &middot;
[Novidades](#novidades) &middot;
[Backend](https://github.com/znt10/FechaCaixa-back) &middot;
[Frontend](https://github.com/znt10/FechaCaixa-front) &middot;
[Quick start](#quick-start)

</div>

---

> [!IMPORTANT]
> ### 🔑 Conta de teste — entre no painel e veja funcionando
>
> | | |
> |:--|:--|
> | **Email** | `teste@email` |
> | **Senha** | `teste-12345` |
>
> Use essas credenciais na tela de login do painel da gerência.

---

## Veja funcionando

<table>
  <tr>
    <td align="center" width="30%"><b>📱 A loja lança o turno</b></td>
    <td align="center"><b>🖥️ A gerência confere e acompanha</b></td>
  </tr>
  <tr>
    <td valign="top"><img src="docs/media/formulario-da-loja.gif" alt="O celular da loja digita o código da empresa, preenche o fechamento do turno, confere e envia" width="100%"></td>
    <td valign="top"><img src="docs/media/painel-da-gerencia.gif" alt="O painel: total do dia, correção por loja, gráficos do mês, custos e margem e gráficos dos comprovantes" width="100%"></td>
  </tr>
  <tr>
    <td valign="top"><sub>Código da empresa uma vez só → loja, turno, formas de pagamento, troco, vendas por item e despesas → conferência antes de enviar.</sub></td>
    <td valign="top"><sub>Login → total do dia e loja que falta lançar → correção por loja → gráficos do mês → custos e margem → para onde foi o dinheiro.</sub></td>
  </tr>
</table>

> As telas usam dados de demonstração de uma empresa fictícia
> ("Salgaderia Primavera").

---

## Novidades

O que entrou por último (novembro e dezembro de 2026):

| Quando | O que mudou |
|---|---|
| 19/12 | **Gráficos dos comprovantes em pizza** — rosca por grupo, com as categorias, e uma rosca por loja |
| 18/12 | **Desativar arquiva, excluir só no arquivado** — catálogo, gerentes e funcionários: o histórico não some por engano |
| 18/12 | **Troco no fechamento** — pergunta opcional, ligada por empresa; o valor fica anotado e não muda o total |
| 15/12 | **Comprovantes**: totais por grupo, categorias editáveis e a categoria tirada do assunto do e-mail |
| 14/12 | **Página inicial pública e SEO** — título, descrição, prévia do link no WhatsApp e sitemap |
| 11/12 | **Custos e margem** — insumos, ficha técnica, custo e margem de cada produto, **lucro do mês**, **estoque**, **compras pelo QR Code do cupom (NFC-e)** e **produção** |
| 11/12 | **Primeiros passos** — um roteiro no primeiro acesso do painel |
| 11/12 | **Preview** — banco, API e front da branch `preview` num endereço só, para testar antes da `main` |
| 10/12 | **Custos fixos** — débito automático, aviso de vencimento e *Marcar como pago* sem comprovante |
| 10/12 | Conta de consumo: o endereço do imóvel é lido e escolhe a loja |
| 04/12 | **Delivery**, **caixa de e-mail própria da empresa** e **sócio de várias empresas** (só leitura) |
| 26/11 | **Modo supermercado** (fechamento por caixa) e **loja pequena** (sem gerente, lança no nome da empresa) |

---

## Em resumo

Loja pequena fecha o caixa no caderno: quanto entrou em dinheiro, em cartão e
em Pix, quem retirou dinheiro da gaveta, o que foi gasto, o que os funcionários
consumiram. O caderno vai para a gerência no fim da semana, e aí já não dá para
perguntar a ninguém por que a conta não bateu.

| | |
|---|---|
| 📱 **Formulário sem login** | o celular da loja entra uma vez com o código da empresa e vira o caixa daquele balcão |
| 🕐 **Turno a turno** | manhã e tarde nos dias comuns; domingo e feriado são um turno só, com feriados nacionais calculados |
| 🧾 **Saídas separadas** | retirada, despesa, consumo dos funcionários e desperdício de salgados — cada um no seu lugar; o troco fica anotado à parte |
| 📊 **Painel da gerência** | por loja, por período, com gráficos, planilha para exportar e o que ainda falta lançar |
| 📄 **Notas fiscais** | importa o XML da NF-e, e a mesma nota não entra duas vezes |
| 💰 **Custos e margem** | ficha técnica de cada produto, lucro do mês, estoque, compras pelo cupom e produção |
| 🧾 **Comprovantes e boletos** | comprovantes lidos do e-mail (a leitura do arquivo é feita pelo Claude), custos fixos do mês e boletos a pagar |
| 🛵 **Delivery** | quanto cada loja recebeu de cada plataforma de entrega no mês |
| 🏢 **Várias empresas** | cada uma com as suas lojas, funcionários e código de acesso — isoladas na API, não só na tela |

**Stack:** Django + DRF + Celery + MySQL no backend, Next.js 16 + TypeScript no
frontend, JWT em cookie HTTP-only, tudo em Docker.

---

## O formulário da loja

Quem fecha o caixa é quem estava no balcão, no fim do expediente, com pressa.
Por isso o formulário **não tem login**.

A empresa tem um **código de acesso** (algo como `PRIM-4821`). O aparelho digita
esse código uma vez e recebe um cookie HTTP-only que vale 180 dias. Daí em
diante, abrir `/<empresa>` já mostra o formulário das lojas daquela empresa. A
empresa sai sempre desse cookie — nunca de um parâmetro na URL.

Três decisões que acompanham:

- **O código aceita do jeito que a pessoa digitar.** `prim 4821`, `PRIM4821` e
  `PRIM-4821` são a mesma pessoa acertando o código. O teclado do celular
  capitaliza sozinho, e ninguém digita o hífen.
- **Tentativa de código tem teto por IP**, e continua tendo para quem está
  logado. O throttle padrão do DRF para anônimo devolve `None` para requisição
  autenticada, o que deixaria qualquer conta tentar códigos sem limite.
- **Instala como app (PWA).** E avisa quando sai versão nova, sem recarregar a
  tela por cima de um lançamento pela metade.

Antes de enviar, o formulário mostra uma **revisão** com o total do turno.
É o último momento em que quem lançou ainda está com o dinheiro na mão.

---

## O painel da gerência

| Tela | O que responde |
|---|---|
| **Fechamentos** | o que foi lançado; conferir, corrigir, cancelar ou lançar um turno retroativo |
| **Por loja** | quanto cada loja fez no período e quais turnos ainda não chegaram |
| **Saídas** | retiradas (e quem retirou), despesas, consumo por funcionário, desperdício por salgado |
| **Gráficos** | formas de pagamento por loja, turno e período, em rosca ou colunas |
| **Notas fiscais** | as NF-e importadas, por loja e por plano de contas |
| **Custos** | lucro do mês, custo × preço × margem de cada produto, insumos, estoque, compras e produção |
| **Comprovantes** | os gastos lidos do e-mail ou enviados pelo site, com categoria, loja e gráficos |
| **Custos fixos** | aluguel, energia, internet: o que já foi pago no mês e o que está atrasado |
| **Boletos** | o que a loja fotografou para pagar, a pagar e pagos |
| **Delivery** | o mês de cada loja em cada plataforma de entrega |
| **Catálogo** | os salgados da empresa, para vendas e desperdício serem contados por item |
| **Empresa** | código de acesso, lojas (com CNPJ), funcionários, quem pode retirar dinheiro, aparelhos conectados |

Quatro perfis, e a fronteira mora na API:

| Grupo | O que alcança |
|---|---|
| `Admin` | tudo, mais o Django Admin |
| `Gerente` | a própria empresa — e o painel |
| `Funcionario` | o painel: vê, confere e corrige. Não administra a empresa |
| `Socio` | só consulta, mas todas as empresas do grupo dele num login só |

O isolamento por empresa está no `get_queryset` de cada ViewSet: quem chamar a
API direto continua vendo só a própria conta. E cada rota que o funcionário
**não** pode alcançar tem um teste próprio — afrouxar uma delas quebra a suíte
em vez de virar notícia.

---

## Telas

<table>
  <tr>
    <td width="50%"><img src="docs/media/painel.png" alt="Painel do dia"><br><sub><b>Painel</b> — total do dia e quem falta lançar</sub></td>
    <td width="50%"><img src="docs/media/por-loja.png" alt="Correção por loja"><br><sub><b>Por loja</b> — abrir o turno e corrigir</sub></td>
  </tr>
  <tr>
    <td><img src="docs/media/graficos.png" alt="Gráficos do mês"><br><sub><b>Gráficos</b> — formas de pagamento por dia</sub></td>
    <td><img src="docs/media/saidas.png" alt="Saídas"><br><sub><b>Saídas</b> — para onde foi o dinheiro da gaveta</sub></td>
  </tr>
  <tr>
    <td><img src="docs/media/custos-produtos.png" alt="Custos e margem por produto"><br><sub><b>Custos e margem</b> — custo, preço e margem de cada produto</sub></td>
    <td><img src="docs/media/custos.png" alt="Lucro do mês"><br><sub><b>Lucro do mês</b> — vendas do fechamento × margem da ficha</sub></td>
  </tr>
  <tr>
    <td><img src="docs/media/comprovantes-graficos.png" alt="Gráficos dos comprovantes"><br><sub><b>Comprovantes</b> — rosca por grupo e por loja</sub></td>
    <td><img src="docs/media/boletos.png" alt="Boletos a pagar"><br><sub><b>Boletos</b> — vencidos e a vencer</sub></td>
  </tr>
  <tr>
    <td><img src="docs/media/delivery.png" alt="Delivery do mês"><br><sub><b>Delivery</b> — cada loja em cada plataforma</sub></td>
    <td><img src="docs/media/empresa.png" alt="Tela da empresa"><br><sub><b>Empresa</b> — código de acesso, lojas e formulário</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/media/m-escolha.png" alt="Escolha do aparelho" width="24%">
  <img src="docs/media/m-codigo.png" alt="Código da empresa" width="24%">
  <img src="docs/media/m-formulario.png" alt="Formulário do turno" width="24%">
</p>
<p align="center"><sub>O formulário no celular da loja: escolher o uso do aparelho, digitar o código da empresa uma vez e lançar o turno.</sub></p>

---

## Notas fiscais

Um módulo ligado por empresa. A gerente sobe o XML da NF-e, e o backend:

- lê o XML com proteção contra expansão de entidades (há um teste com uma
  "bomba" de entidades);
- recusa nota de saída, nota cujo destinatário não é uma loja da empresa, e
  nota que já foi lançada;
- classifica a despesa num plano de contas (grupo → elemento → fornecedor).

A regra central: **nenhuma despesa entra sem prova, e a mesma prova não entra
duas vezes.** Ela vive num serviço que não conhece HTTP, para que a leitura
automática de uma caixa de e-mail, no futuro, obedeça exatamente à mesma regra.

---

## Arquitetura

```text
     celular da loja                         gerência
    exemplo.com/primavera                exemplo.com/fechamentos
     (cookie do aparelho)                  (login, JWT em cookie)
             │                                     │
             └──────────────────┬──────────────────┘
                                ▼
              ┌───────────────────────────────────┐
              │   Frontend — Next.js 16             │
              │   proxy.ts: rota pública, painel    │
              │   por papel, endereço de empresa    │
              │   /backend/* → rewrite para a API   │
              └─────────────────┬─────────────────┘
                                │  mesmo domínio: os cookies HTTP-only
                                │  do Django viram first-party
                                ▼
              ┌───────────────────────────────────┐
              │   Backend — Django + DRF            │
              │   empresa sempre do cookie ou do    │
              │   usuário, nunca da URL             │
              └───────┬──────────────────┬────────┘
                      ▼                  ▼
               ┌────────────┐      ┌────────────┐
               │   MySQL     │      │   Redis     │
               └────────────┘      └──────┬─────┘
                                          ▼
                                   ┌────────────┐
                                   │   Celery    │
                                   │ worker+beat │
                                   └────────────┘
```

O front **nunca chama a API direto**. Toda chamada vai para `/backend/...` no
próprio domínio, e o servidor do Next reescreve para o Django. É isso que faz o
navegador tratar os cookies do backend como first-party — e é por isso que o
front não tem nenhuma variável `NEXT_PUBLIC_` apontando para a API.

Toda resposta sob `/api/` sai com `Cache-Control: no-store`. Sem isso, a lista
de lojas ficava congelada no celular da loja mesmo depois de recarregar: o
pedido nem saía do aparelho.

---

## Como está organizado

Este repositório é o guarda-chuva. O código vive em dois repositórios
independentes, ligados aqui como submódulos:

```text
FechaCaixa/
├── backend/    → znt10/FechaCaixa-back    Django + DRF + Celery + MySQL
└── frontend/   → znt10/FechaCaixa-front   Next.js 16 + React 19 + TypeScript
```

Cada um tem o próprio README, com variáveis de ambiente, comandos e as decisões
internas daquele lado.

O backend sobe e testa **sozinho** — o front depende dele, não o contrário.

---

## Quick start

### Pré-requisitos

- **Docker** e **Docker Compose**
- **Git**

### Clonar

Com os submódulos — sem a flag, `backend/` e `frontend/` vêm vazias:

```bash
git clone --recurse-submodules https://github.com/znt10/FechaCaixa.git
cd FechaCaixa
```

Se já clonou sem a flag:

```bash
git submodule update --init --recursive
```

### Backend primeiro

```bash
cd backend
cp .env.example .env      # o arquivo documenta cada variável
docker compose up -d --build
```

Sobe MySQL, Redis, a API em `localhost:8000`, o worker e o beat. Ao subir, o
entrypoint aplica as migrations, cria os grupos e o usuário admin a partir do
`.env`.

| Onde | URL |
|---|---|
| API | http://localhost:8000 |
| Swagger | http://localhost:8000/api/schema/swagger/ |
| Admin Django | http://localhost:8000/admin/ |

### Frontend

O front entra na rede do compose do backend, então ele precisa estar de pé:

```bash
cd ../frontend/frontend
cp .env.example .env.local
docker compose up
```

- `http://localhost:3000/login` — o painel
- `http://localhost:3000/fechamento` — a entrada do formulário, pelo código da empresa

Crie a empresa, as lojas e o código de acesso pelo Django Admin ou pela tela
**Empresa** do painel.

### Testar

```bash
cd backend           && docker compose exec api python manage.py test app --noinput
cd frontend/frontend && npm test
```

---

## Tecnologias

**Backend** — Python 3.12, Django 6, Django REST Framework, SimpleJWT (cookie
HTTP-only), drf-spectacular, Celery + Redis, MySQL, openpyxl (planilha), API do
Claude (leitura de comprovantes e boletos), Docker Compose

**Frontend** — Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4,
HeroUI, TanStack Query, Zustand, Vitest

---

## Histórico

O FechaCaixa nasceu do [Unistock](https://github.com/znt10/Unistock), um
sistema de estoque e pedidos. Estoque, PDV, pedidos e notificações foram
removidos quando o foco virou o caixa — alguns comentários no código ainda
citam o Unistock, sempre para explicar por que algo é do jeito que é.

---

## Licença

MIT — veja o arquivo `LICENSE` em cada repositório
([backend](https://github.com/znt10/FechaCaixa-back/blob/main/LICENSE),
[frontend](https://github.com/znt10/FechaCaixa-front/blob/main/LICENSE)).

---

<p align="center">
  Feito por <a href="https://github.com/znt10">znt10</a>
</p>
