# 🏢 Condeli — plataforma de administração de condomínios

**Projeto em equipe de três amigos · Responsável por toda a parte técnica (Full Stack): [Daniel Viana Dias](https://github.com/danielV342)**

A ideia do Condeli nasceu com dois amigos; eu desenvolvi o app, a API, o banco de dados, os pagamentos e a infraestrutura.

O Condeli junta num só lugar o que o condomínio precisa: cobranças com Pix e boleto, avisos, reservas, assembleias online, portaria e mais. Ele tem **app para Android e iPhone**, uma **versão web para síndicos** e uma **API própria**.

🔗 Site: [condeli.com.br](https://condeli.com.br)

> 🔒 O código-fonte é **privado** (produto comercial). Este repositório é uma vitrine: mostra o que o sistema faz, como ele é organizado e as tecnologias usadas. Posso apresentar o código em entrevista.

---

## 📌 Números do projeto

| | |
|---|---|
| 📱 Plataformas | Android, iOS e Web, com **um único código** (Kotlin Multiplatform) |
| ⚙️ API | cerca de **165 rotas** REST |
| ✅ Testes | mais de **200 testes automatizados** |
| 👥 Perfis de usuário | Síndico, Morador, Portaria e Comerciante parceiro |
| 🚀 Publicação | automática a cada mudança aprovada (CI/CD) |

---

## 📸 Telas

### 🏠 Morador
<table><tr>
<td align="center" width="25%"><img src="prints/01-inicio-morador.webp" width="200" alt="Início: último aviso, valor em aberto e serviços"><br><sub>Início: último aviso, valor em aberto e serviços</sub></td><td align="center" width="25%"><img src="prints/02-financeiro-morador.webp" width="200" alt="Financeiro: pagar com Pix, boleto ou cartão"><br><sub>Financeiro: pagar com Pix, boleto ou cartão</sub></td><td align="center" width="25%"><img src="prints/03-nova-solicitacao.webp" width="200" alt="Pedido de manutenção ou ocorrência com fotos"><br><sub>Pedido de manutenção ou ocorrência com fotos</sub></td><td align="center" width="25%"><img src="prints/05-enquetes.webp" width="200" alt="Enquetes do condomínio"><br><sub>Enquetes do condomínio</sub></td>
</tr></table>

### 🧑‍💼 Síndico
<table><tr>
<td align="center" width="25%"><img src="prints/06-inicio-sindico.webp" width="200" alt="Painel: resumo financeiro e acesso rápido"><br><sub>Painel: resumo financeiro e acesso rápido</sub></td><td align="center" width="25%"><img src="prints/07-financeiro-sindico.webp" width="200" alt="Financeiro: arrecadação, inadimplência e Excel"><br><sub>Financeiro: arrecadação, inadimplência e Excel</sub></td><td align="center" width="25%"><img src="prints/04-transparencia.webp" width="200" alt="Transparência: entradas, saídas e comprovantes"><br><sub>Transparência: entradas, saídas e comprovantes</sub></td>
</tr></table>

> Telas com dados de teste. O app tem tema claro e escuro e 3 paletas de cores.

---

## 🧭 Arquitetura

```mermaid
flowchart LR
    subgraph Clientes
        A[📱 App Android]
        I[📱 App iPhone]
        W[💻 Painel web do síndico]
    end

    subgraph Servidor
        CF[Cloudflare<br/>HTTPS]
        N[Nginx]
        API[API Python<br/>FastAPI]
        DB[(PostgreSQL)]
    end

    MP[💳 Mercado Pago<br/>Pix · boleto · cartão]
    FB[🔔 Firebase<br/>notificações]

    A & I & W -- REST / JSON --> CF --> N --> API --> DB
    API -- cria cobrança --> MP
    MP -- webhook: pagamento confirmado --> API
    API -- push --> FB --> A & I
```

```mermaid
flowchart LR
    D[👨‍💻 Mudança no código] --> G[GitHub]
    G --> T[GitHub Actions<br/>roda os testes]
    T -- ✓ passou --> IMG[Gera imagem Docker<br/>e o APK]
    IMG --> S[Servidor atualizado<br/>sozinho]
    T -- ✗ falhou --> X[Nada é publicado]
```

---

## ✨ Funções

### 💰 Financeiro
- Cobranças mensais e avulsas com **Pix (QR code e copia-e-cola), boleto e cartão**, pelo Mercado Pago
- Confirmação **automática** do pagamento por webhook
- **Multa e juros** por atraso calculados na hora
- Lembretes de vencimento por notificação
- **Relatório de inadimplência** e **negociação de dívidas** (desconto, nova data)
- **Recibo em PDF**, **informe anual para o Imposto de Renda** e **planilha Excel**

### 📢 Comunicação
- **Avisos** com confirmação de leitura (o síndico vê quem leu)
- **Chamados** de manutenção e ocorrências
- **Enquetes** rápidas com resultado em gráfico
- **Assembleias online** com voto por unidade ou por fração ideal (Lei 14.309/2022) e geração de ata

### 🏊 Dia a dia
- **Reservas** de áreas comuns, com regras por área (taxa, aprovação, antecedência, limite por mês)
- **Portaria**: encomendas com código de retirada, visitantes autorizados pelo morador e **livro de ocorrências**
- **Portal da Transparência**: despesas com comprovante e resumo do mês
- **Clube de Vantagens**: comerciantes parceiros vendem pelo app e o morador ganha **cashback** como desconto na taxa do condomínio

### 🔐 Conta e privacidade
- Cadastro por **convite com link ou QR code**
- Recuperação de senha por e-mail
- Termos de uso, exportação dos próprios dados e exclusão de conta (**LGPD**)

---

## 🛠️ Tecnologias

| Parte | Tecnologias |
|---|---|
| **App (Android, iOS e Web)** | Kotlin · Kotlin Multiplatform · Compose Multiplatform · Ktor · kotlinx.serialization · Kotlin/Wasm (web) |
| **API** | Python · FastAPI · SQLAlchemy · PostgreSQL · JWT · pytest |
| **Pagamentos** | Mercado Pago (Pix, boleto, cartão, webhooks, split de pagamento) |
| **Notificações** | Firebase Cloud Messaging |
| **Infraestrutura** | Linux (Ubuntu) · Docker Compose · Nginx · Cloudflare |
| **Qualidade e entrega** | GitHub Actions (testes + deploy automático) · Sentry (monitoramento de erros) |

---

## 💡 Alguns desafios técnicos que resolvi

- **Um código, três plataformas:** as telas e as regras do app são escritas uma vez só, em Kotlin, e rodam no Android, no iPhone e no navegador.
- **Pagamento que se confirma sozinho:** o Mercado Pago avisa a API por webhook; a API confere o pagamento, marca a cobrança como paga e notifica o morador.
- **Cada um vê só o que pode:** síndico, morador, portaria e comerciante têm permissões diferentes, e cada condomínio só usa as funções que contratou.
- **Votação com validade legal:** um voto por unidade em cada pauta, definitivo, com peso pela fração ideal quando o condomínio escolhe essa regra.
- **Publicar sem medo:** toda mudança passa por mais de 200 testes antes de chegar ao servidor.

---

## 📫 Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/daniel-viana-b4bb7a26b/)
[![E-mail](https://img.shields.io/badge/E--mail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vianadiasdaniel2@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/danielV342)
