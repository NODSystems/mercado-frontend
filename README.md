# NODSystems

**Sistema web de gestão para pequenos comércios**: ponto de venda, estoque, financeiro, equipe com permissões, relatórios e assinatura de planos, tudo no navegador do computador ou do celular.

🔗 **Acesse:** [nodsystems.vercel.app](https://nodsystems.vercel.app)
🧪 **Conta de demonstração:** `dono@demo.nod` · senha `demo12345` (também há `gerente@`, `vendedor@` e `estoque@demo.nod`, com a mesma senha)
⏳ O servidor gratuito "dorme" sem uso: o primeiro acesso pode levar uns 30 segundos.

![Página inicial](docs/screenshots/home.png)

## O que o sistema faz

- **PDV:** venda por leitor de código de barras, pela câmera do celular ou por busca; produto por peso, desconto, troco e cancelamento com devolução ao estoque.
- **Estoque:** cadastro pelo código de barras, entradas, saídas, ajustes, histórico, alerta de estoque baixo e **importação do XML da NF-e** para dar entrada em uma carga inteira.
- **Financeiro:** vendas e pagamentos da equipe entram sozinhos; contas e compras são lançadas à mão.
- **Equipe:** convite por e-mail, cargos (gerente, vendedor, estoquista) e permissões conferidas no back-end a cada requisição.
- **Relatórios:** indicadores do período com exportação em PDF e Excel.
- **Planos:** plano grátis com limites e plano pago por assinatura (Pix, boleto ou cartão), integrado ao gateway Asaas (ambiente de testes).
- **Conta:** confirmação de e-mail, recuperação de senha, sessões abertas e encerramento remoto.

| Visão geral | PDV |
|---|---|
| ![Visão geral](docs/screenshots/painel.png) | ![PDV](docs/screenshots/pdv.png) |
| **Estoque** | **Financeiro** |
| ![Estoque](docs/screenshots/estoque.png) | ![Financeiro](docs/screenshots/financeiro.png) |

<p align="center"><img src="docs/screenshots/pdv-celular.png" alt="PDV no celular" width="260"></p>

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Front-end (este repositório) | React 19, TypeScript, Vite, React Router, Bootstrap, ZXing (leitura de código de barras), pdfmake e ExcelJS |
| Back-end ([repositório](https://github.com/NODSystems/mercado-backend-publico)) | Node.js, Express, TypeScript, MySQL, JWT em cookie httpOnly, bcrypt |
| Integrações | Asaas (cobrança e webhook), Brevo (e-mails transacionais) |
| Hospedagem | Vercel (front), Render (API), TiDB Cloud (banco MySQL) |

## Arquitetura

```
Navegador ──HTTPS──► Vercel (React) ──/api──► Render (API Express) ──SQL──► TiDB Cloud (MySQL)
                                                   │ ▲
                                                   ▼ │ webhook
                                            Asaas (cobrança)   Brevo (e-mail)
```

O front-end não guarda regra de negócio: login, permissões por cargo, estoque e cobrança são validados na API. Venda e cancelamento rodam em transação, travando os produtos para que duas vendas simultâneas não deixem o estoque negativo.

## Equipe

Projeto da disciplina de Análise de Sistemas (2026), desenvolvido por:

- Breno Correia Chiaradia Santos
- Felipe Henrique de Castilho
- João Nicolas da Silva
- Lucas Eduardo de Aquino Santos
- Luiz Fernando Nicassio De Oliveira

## Como rodar localmente

1. Suba o backend (`npm run dev` no repositório do backend, porta 3333). No `.env` dele, `FRONTEND_URL` deve ser `http://localhost:5173`.
2. Aqui no frontend:

```bash
npm install
npm run dev
```

3. Abra `http://localhost:5173`.

O endereço da API vem de `VITE_API_URL` (copie `.env.example` para `.env.local` se precisar mudar). Sem ele, usa `http://localhost:3333`.

## Abrir no celular (câmera para ler código de barras)

O celular só libera a câmera em sites `https`. Com o computador e o celular **na mesma rede Wi-Fi**:

```bash
npm run dev:rede
```

1. O Vite mostra o endereço da rede, por exemplo `https://192.168.0.15:5173`. Abra esse endereço no celular.
2. O navegador avisa que o certificado não é confiável. Toque em **Avançado → Continuar**. O certificado é de desenvolvimento.
3. As chamadas à API passam pelo próprio Vite (`/api` → `http://localhost:3333`). O backend continua rodando normalmente no computador.

No computador, `npm run dev` (http://localhost:5173) também libera a webcam.

## Telas

Todas usam dados do backend.

| Tela | O que faz |
|------|-----------|
| Cadastro e login | Conta com confirmação de e-mail; sessão por cookie |
| Minhas empresas | Escolhe em qual empresa trabalhar |
| Visão Geral | Vendas de hoje e do mês, gráfico da semana, estoque baixo, convites pendentes e últimas vendas |
| PDV | Venda por leitor USB, câmera ou busca; produto por peso; desconto, troco; cancelamento com devolução ao estoque |
| Estoque | Cadastro pelo código de barras (câmera, leitor ou digitado), entradas, saídas, ajustes e histórico |
| Financeiro | Vendas e salários entram sozinhos; lançamentos manuais de contas e compras |
| Relatórios | Indicadores do período e exportação em PDF e Excel |
| Equipe | Convites, cargos, permissões, inativação e pagamentos |
| Perfil | Nome, senha e últimos logins |

Cada cargo vê só o que pode usar:
- **Vendedor:** PDV e as próprias vendas.
- **Estoquista:** movimenta o estoque, mas não cadastra produtos.
- **Gerente:** quase tudo, exceto pagar e remover funcionários.

## Publicar na Vercel

1. Em https://vercel.com: **Add New → Project** e importe este repositório. A Vercel reconhece o Vite sozinha: build `npm run build`, pasta `dist`.
2. Não precisa de variável de ambiente: o `.env.production` já aponta a API para `/api`.
3. O `vercel.json` faz duas coisas:
   - repassa `/api/...` para o backend no Render (`https://nodsystems-api.onrender.com`). Se o endereço do Render for outro, troque ali;
   - devolve o `index.html` para as rotas do React (`/pdv`, `/estoque`...).
4. Depois de publicar, coloque o endereço da Vercel em `FRONTEND_URL` e `API_URL` (com `/api`) no Render.

O site da Vercel é `https`, então a câmera do celular funciona direto, sem `dev:rede`.

O passo a passo do backend e do banco está no README do [backend](https://github.com/NODSystems/mercado-backend-publico).

## Dados para apresentação

No backend, `npm run demo` cria o "Mercado Demonstração", com 30 dias de vendas fictícias. Senha de todas as contas: `demo12345`.
- `dono@demo.nod`
- `gerente@demo.nod`
- `vendedor@demo.nod`
- `estoque@demo.nod`

Arquivos principais da integração: `src/services/api.ts` (requisições), `src/services/produtos.ts` e `src/data/negocio.ts` (produtos, vendas e financeiro), `src/contexts/AuthContext.tsx` (usuário logado e empresa selecionada) e `src/components/RotaProtegida.tsx` (bloqueia páginas sem login).
