# Landing Page - Dados

Uma landing page estática que demonstra a apresentação visual e textual de um produto/serviço voltado para coleta e visualização de dados. Este repositório contém um protótipo simples baseado em HTML/CSS (arquivo principal: `index.html`) pensado para servir como ponto de partida, material de apresentação (pitch) ou como template leve para projetos web estáticos.

---

## Sumário

- [Visão Geral](#visão-geral)
- [Status do Projeto](#status-do-projeto)
- [Demonstração](#demonstração)
- [Principais Features](#principais-features)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Instalação e Execução Local](#instalação-e-execução-local)
- [Estrutura do Repositório](#estrutura-do-repositório)
- [Como Contribuir](#como-contribuir)
- [Roadmap / Features Futuras](#roadmap--features-futuras)
- [Boas Práticas e Considerações](#boas-práticas-e-considerações)
- [Licença](#licença)
- [Créditos e Contato](#créditos-e-contato)

---

## Visão Geral

O objetivo deste projeto é oferecer uma landing page enxuta e visualmente atrativa que descreva soluções relacionadas a dados (analytics, relatórios, dashboards). A implementação atual é propositalmente simples e focada em:

- Estrutura semântica e acessível com HTML5.
- Estilo e layout responsivo com CSS (pronto para customização ou integração com frameworks CSS).
- Fácil deploy como site estático (GitHub Pages, Netlify, Vercel ou qualquer servidor de arquivos estáticos).

Este repositório é ideal para desenvolvedores que precisam de um ponto de partida para apresentar produtos/serviços de dados, ou para designers que desejam prototipar conteúdo sem backend.

## Status do Projeto

- Estado: MVP / Prototype
- Última atualização: consulte o histórico de commits

## Demonstração

- Arquivo principal: `index.html`
- Abra `index.html` em qualquer navegador moderno para visualizar a página.

## Principais Features

- Layout responsivo básico (desktop / tablet / mobile)
- Estrutura semântica usando tags HTML5 (header, main, section, footer)
- Seção de hero (headline, descrição curta, call-to-action)
- Seção de features / benefícios
- Seção de contato ou call-to-action secundária
- CSS organizado e pronto para customização

## Tecnologias Utilizadas

- HTML5
- CSS3 (vanilla)

Observação: o projeto foi mantido sem dependências externas de frontend para facilitar deploy como site estático. Se desejar, pode-se integrar facilmente frameworks como Bootstrap, Tailwind CSS ou bibliotecas JS para interatividade.

## Instalação e Execução Local

Requisitos mínimos: um navegador moderno.

Passos para rodar localmente (macOS / Linux / Windows com shell compatível):

```zsh
# 1) Clone o repositório (se ainda não tiver feito)
git clone <URL-do-repositório>
cd landing-page-dados

# 2) Abrir diretamente no navegador (duas maneiras comuns):
# a) Abrir o arquivo index.html no Finder/Explorer ou arrastar para o navegador
open index.html   # macOS - abre o index.html no navegador padrão

# b) Servir via um servidor estático simples (recomendado para rotas relativas e CORS) — exemplo com Python 3:
python3 -m http.server 8000
# Em seguida, abra http://localhost:8000 no navegador
```

Dica: servidores estáticos evitam problemas com algumas features que requerem origem (origin) HTTP.

## Estrutura do Repositório

```
landing-page-dados/
├─ index.html          # Página principal (entrada)
├─ README.md           # Documentação (este arquivo)
└─ (possível pasta assets/ para imagens, css/ para estilos, js/ para scripts)
```

Observação: o repositório atual contém apenas `index.html` e este `README.md`. Recomenda-se adicionar pastas `assets/`, `css/` e `js/` conforme o projeto evolui.

## Como Contribuir

Contribuições são bem-vindas! Siga estes passos simples:

1. Fork o repositório.
2. Crie uma branch: `git checkout -b feat/minha-melhoria`.
3. Faça commits pequenos e claros.
4. Abra um Pull Request descrevendo a mudança e o motivo.

Sugestões de contribuição:

- Melhorias de acessibilidade (WCAG)
- Responsividade e testes em vários dispositivos
- Adição de build tool (parcel/webpack/Vite) se quiser migrar para um setup com bundling
- Adição de testes automatizados para markup/integração (ex.: Lighthouse, HTML validator)

## Roadmap / Features Futuras

Lista de ideias de curto e médio prazo (prioridade sugerida):

- Adicionar pasta `assets/` com imagens otimizadas e SVGs.
- Externalizar estilos para `css/styles.css` e adotar metodologia (BEM, OOCSS, etc.).
- Integrar um sistema de design simples (cores, tipografia, tokens) e um arquivo `theme.md`.
- Adicionar animações leves com CSS e/ou micro-interações com JavaScript.
- Criar variações de conteúdo (ex.: versão para produto, versão para agência).
- Pipeline de deploy automático via GitHub Actions para publicar em GitHub Pages.
- Integração com formulários (ex.: Netlify Forms, Formspree) para captura de leads.

## Boas Práticas e Considerações

- Acessibilidade: use tags semânticas, texto alternativo nas imagens e contraste adequado.
- Performance: otimizar imagens, minificar CSS e usar cache quando publicar em produção.
- SEO: meta tags básicas, viewport, e estrutura de título apropriada (H1 por página).
- Internacionalização: separar conteúdo textual para facilitar traduções no futuro.

## Testes e Validação

- Dicas rápidas para validação local:
	- Rodar auditoria com Lighthouse (Chrome DevTools).
	- Validar HTML via https://validator.w3.org/.
	- Testar responsividade com DevTools e dispositivos reais.

## Deploy

Opções simples para deploy estático:

- GitHub Pages: habilitar Pages nas configurações do repositório.
- Netlify / Vercel: conectar o repositório e publicar automaticamente.
- Servidores estáticos (S3 + CloudFront, Firebase Hosting, Surge.sh).

## Licença

Este repositório está disponível sob a licença MIT — veja o arquivo `LICENSE` (se não existir, crie um arquivo `LICENSE` com o texto da MIT License). A MIT License permite uso, modificação e redistribuição com poucas restrições.

## Créditos e Contato

- Autor / Mantainer: (adicione o seu nome ou organização)
- Repositório base: `landing-page-dados`

Para dúvidas, sugestões ou contribuições, abra uma issue ou envie um pull request.

---

Obrigado por utilizar este template — ele foi pensado para ser um ponto de partida claro e prático para apresentar projetos relacionados a dados.
