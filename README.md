# PDV e gestão para loja de varejo

Sistema de frente de caixa e gestão que desenvolvi para uma loja de varejo e que está em uso no dia a dia da loja. Por isso o código-fonte fica num repositório privado. Este repositório apresenta o projeto: o que o sistema faz, como foi construído e as decisões que tomei, sem expor o código nem dados reais.

## Telas

![Apresentação do sistema](docs/1794865788706.jpg)

![Frente de caixa](docs/1794865788805.jpg)

## O que o sistema faz

- **Frente de caixa:** registro de vendas com forma de pagamento, cancelamento de venda e comprovante.
- **Caixa:** abertura, sangrias e fechamento, com histórico de caixas anteriores.
- **Produtos:** cadastro e edição, com importação em lote a partir de arquivo JSON.
- **Finanças:** lançamento de despesas e painel com filtro por período.
- **Histórico de vendas** por período.
- **Backup:** exportação e restauração dos dados, com espaços de backup separados e cópia criptografada no Cloudflare R2.
- **Acesso por PIN**, com tela de bloqueio e troca de PIN.
- **Aplicativo instalável (PWA)**, com indicador de quando o sistema está sem conexão, e tela de atualizações.

## Stack

| Parte | Tecnologia |
|---|---|
| Front-end | React 19, TypeScript, Vite, Tailwind CSS |
| Back-end | Node.js com Express, em TypeScript |
| Persistência | Arquivo JSON local, numa pasta de dados configurável |
| PWA | vite-plugin-pwa |
| Backup na nuvem | Cloudflare R2, com criptografia AES-256 |
| Código compartilhado | Tipos e regras de dinheiro usados pelo front e pelo back |

## Arquitetura

```mermaid
flowchart LR
    U[Navegador / PWA<br/>React + TypeScript] -->|API REST| S[Servidor Express<br/>autenticação, vendas, caixa, finanças]
    S --> D[(Arquivo JSON local<br/>na máquina da loja)]
    S --> B[(Backup criptografado<br/>Cloudflare R2)]
    T[shared/<br/>tipos e dinheiro] -.-> U
    T -.-> S
```

O front-end é dividido em páginas (caixa, produtos, finanças, histórico, backup, configurações e atualizações) que conversam com a API por um cliente HTTP único. No servidor, a autenticação, as regras de negócio e o acesso aos dados ficam em módulos separados.

## Decisões de projeto

- **Os dados ficam na loja.** O sistema roda no computador da loja e guarda tudo localmente, então continua vendendo sem internet. A nuvem guarda só o backup, criptografado com AES-256, no Cloudflare R2.
- **Dinheiro em centavos.** Valores são guardados como inteiros em centavos e só formatados em reais na hora de exibir, para evitar erro de arredondamento.
- **PIN protegido.** O PIN é guardado com hash scrypt, a comparação é feita em tempo constante e a sessão fica num cookie.
- **Configuração fora do código.** Caminhos e segredos vêm de variáveis de ambiente, e o repositório só tem um arquivo de exemplo.
- **Tipos compartilhados.** Front e back usam as mesmas definições de tipos, então uma mudança no formato de uma venda aparece como erro de compilação dos dois lados.
- **Verificação das regras de negócio** por um script de testes de domínio.

## Sobre o código

O código é privado porque o sistema está em produção e guarda dados de vendas e finanças do cliente. Posso mostrar o código e o sistema rodando com dados fictícios numa entrevista.

Contato: [jvreisb@outlook.com](mailto:jvreisb@outlook.com) · [Perfil no GitHub](https://github.com/Jaumbitin)
