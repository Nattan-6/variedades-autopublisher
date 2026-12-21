# Variedades AutoPublisher — site público

Site institucional e Política de Privacidade do **Variedades AutoPublisher**, painel local de apoio ao marketing de afiliados, de **uso exclusivo do proprietário**. Responsável: Jhimy Nattan de Souza.

> O aplicativo em si fica em um repositório privado. Este repositório contém apenas as páginas públicas.

## Endereços publicados (GitHub Pages)

| Página | Português (endereços originais, preservados) | English |
|--------|------|---------|
| Institucional | https://nattan-6.github.io/variedades-autopublisher/ | https://nattan-6.github.io/variedades-autopublisher/en/ |
| Política de Privacidade | https://nattan-6.github.io/variedades-autopublisher/politica-de-privacidade.html | https://nattan-6.github.io/variedades-autopublisher/en/privacy-policy.html |

Os endereços em português não mudam, para não invalidar os links já cadastrados em plataformas externas.

## Estado do projeto (resumo fiel ao site)

- **Ativo:** importação do catálogo da Shopee, API oficial de Afiliados da Shopee, seleção inteligente de produtos, rascunhos, revisão e aprovação individual, agendamento local (apenas reserva horários).
- **Aprovado:** acesso **Trial** à API do Pinterest, aprovado em 21/12/2026 após revisão manual (aprovação não é conexão nem publicação).
- **Desenvolvido, em validação:** integração de **leitura** com o Pinterest (OAuth 2.0; permissões iniciais somente `user_accounts:read` e `boards:read`; tokens no Gerenciador de Credenciais do Windows; dados consultados só em memória). **A conexão real ainda não foi realizada.**
- **Futuro, não implementado:** publicação de Pins (aprovação individual de cada Pin); acesso **Standard** pendente (ainda não solicitado).
- **Planejado, não implementado:** revalidação pela API antes de publicar, uso de IA na preparação de textos, Telegram e site de ofertas.

## Estrutura

```
index.html                    Página institucional (PT-BR)
politica-de-privacidade.html  Política de Privacidade (PT-BR)
en/index.html                 Institutional page (EN)
en/privacy-policy.html        Privacy Policy (EN)
style.css                     Estilos compartilhados (sem fontes ou scripts externos)
assets/img/                   Capturas do painel com DADOS FICTÍCIOS
README.md                     Este arquivo
```

Sem scripts, sem cookies, sem analytics e sem recursos de terceiros. Funciona no GitHub Pages sem etapa de build.

## Imagens de demonstração

As imagens em `assets/img/` foram geradas a partir de uma **cópia** do painel rodando com um banco 100% fictício (produtos, lojas, preços, imagens e links inventados e identificados como exemplo). Nenhuma imagem contém dados, credenciais, links rastreados ou caminhos reais. **Não substitua por capturas do painel real.**

## Princípios

- Uso exclusivo do proprietário; sem cadastro de terceiros.
- Somente APIs, feeds e autenticação oficiais; cada publicação é escolhida e aprovada individualmente.
- Links de afiliados sempre identificados.
- Senhas, tokens, chaves de API e credenciais **nunca** são versionados neste repositório.

## Contato

Jhimy Nattan de Souza — jhimynattan@hotmail.com

O Variedades AutoPublisher é um projeto independente. Seu proprietário participa do Programa de Afiliados da Shopee. O aplicativo não é desenvolvido, patrocinado ou endossado pelo Pinterest ou pela Shopee.
