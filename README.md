# Dev.johnn — Página Online e Sistema para Comércios Locais

> Página de vendas do serviço Dev.johnn: seu comércio vendendo sem pagar comissão de aplicativo, com pedido direto no WhatsApp.

![Status](https://img.shields.io/badge/Status-No%20Ar-brightgreen)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Deploy-Vercel-black?logo=vercel)

🔗 **No ar:** https://dev-johnn.vercel.app
📸 **Instagram:** [@dev.johnn](https://instagram.com/dev.johnn)

---

## O que é o Dev.johnn?

O **Dev.johnn** é o serviço de **página online e sistema para comércios locais** — lanchonetes, hamburguerias, salões, barbearias e outros nichos.

A página apresenta o comércio, mostra o cardápio ou os serviços e leva o cliente direto para o **WhatsApp**, sem a comissão de 20–30% dos aplicativos de delivery. Esta é a página de vendas do serviço, com demonstração clicável para o visitante testar antes de contratar.

---

## Funcionalidades

- Abertura premium escura/dourada com **celular de cardápio clicável**
- **Demonstração ao vivo** em abas (lanchonete e salão/barbearia)
- **Calculadora de comissão** do aplicativo de delivery
- **Antes/depois**, como funciona em 7 dias e **tabela comparativa**
- **Nichos atendidos** com imagens próprias em alta resolução
- **Pacotes** com alternância pagamento único x mensalidade
- **Integrações extras** (pagamento online, chatbot WhatsApp, Maps, Instagram, fidelidade, relatórios) com prazo combinado
- **Formulário de amostra grátis** que monta a mensagem no aparelho do visitante
- Seção **"Trabalho no ar"** com arte dos modelos (AgendaFácil, Bella Napoli e VagaCerta AI)
- **Chatbox assistente** que responde tipos de site, preços, formas de pagamento, garantia e integrações
- **Compensação de modo escuro forçado** (Samsung Internet) para manter as cores vivas em qualquer navegador
- Seção **"Quem faz"** e privacidade/LGPD

---

## Tecnologias Utilizadas

| Tecnologia | Uso |
|---|---|
| **HTML5** | Estrutura da página |
| **CSS3** | Visual premium, animações e responsividade |
| **JavaScript** | Demonstração clicável, calculadora, formulário e chatbox assistente |
| **WebP** | Imagens otimizadas em alta resolução |
| **Vercel** | Hospedagem e deploy automático via GitHub |
| **Vercel Web Analytics** | Contagem de visitas anônima e agregada |

---

## Como Funciona

```
1. Visitante chega pela bio do Instagram ou por indicação
        ↓
2. Testa a demonstração clicável (cardápio / agendamento)
        ↓
3. Calcula quanto perde de comissão no aplicativo
        ↓
4. Compara pacotes: pagamento único ou mensalidade
        ↓
5. Tira dúvidas no chatbox assistente (tipos de site, preços e pagamento)
        ↓
6. Pede a amostra grátis pelo formulário ou pelo Instagram
        ↓
7. Aprova a amostra antes de pagar qualquer valor
```

---

## Como Rodar Localmente

### Pré-requisitos

- Um navegador moderno
- Python 3 (opcional, para servir a pasta)

### Instalação

```bash
# Clone o repositório
git clone https://github.com/johnnywiick/dev-johnn.git
cd dev-johnn
```

### Executar

```bash
# Sirva a pasta
python3 -m http.server 8000
```

Acesse: `http://localhost:8000`

---

## Deploy em Produção

O projeto é hospedado na **Vercel**. Este repositório guarda o código-fonte da página; a publicação em produção é feita na Vercel a partir desta mesma versão.

- Frontend: **Vercel** (página estática)
- Domínio: `dev-johnn.vercel.app`
- Visitas: **Vercel Web Analytics** (anônimo e agregado)

---

## Estrutura do Projeto

```
dev-johnn/
├── index.html      # Página completa (HTML, CSS e JavaScript)
├── burger.webp     # Imagem da hamburgueria
├── barber.webp     # Imagem da barbearia
├── pizza.webp      # Nicho: pizzaria
├── estetica.webp   # Nicho: estética
├── pet.webp        # Nicho: pet shop
├── academia.webp   # Nicho: academia
├── loja.webp       # Nicho: loja
├── servicos.webp   # Nicho: serviços
├── johnny.webp     # Foto da seção "Quem faz"
├── trabalhos-arte-v13.webp  # Arte da seção "Trabalho no ar"
└── README.md       # Este arquivo
```

---

## Segurança e Privacidade

- Sem cookies de rastreamento
- Formulário de amostra **não envia nem guarda dados** — a mensagem é montada no aparelho do visitante
- Contagem de visitas anônima e agregada, sem identificar ninguém
- Comunicação criptografada via HTTPS

---

## Desenvolvedor

**Johnny Marcos**
Formado em Análise e Desenvolvimento de Sistemas. Barbacena/MG.

[![GitHub](https://img.shields.io/badge/GitHub-johnnywiick-black?logo=github)](https://github.com/johnnywiick)
[![Instagram](https://img.shields.io/badge/Instagram-%40dev.johnn-E4405F?logo=instagram&logoColor=white)](https://instagram.com/dev.johnn)

---

## Licença

Este projeto é proprietário. Todos os direitos reservados © 2026 Dev.johnn.

