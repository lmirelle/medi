# Oficina colaborativa SOI e MCM

Autoria e organização pedagógica: Profa. Dra. Larissa Mirelle de Oliveira Pereira.

## Publicação

Esta pasta é independente do MEDI. O GitHub Pages publica `index.html`, `app.js`, `style.css` e `apresentacao.html`, sem alterar a página inicial do MEDI. Endereço previsto: https://lmirelle.github.io/medi/oficinas/soi-mcm/.

## Colaboração e armazenamento

A interface é servida pelo GitHub Pages. Nesta etapa, a API e o banco de dados continuam no serviço previamente publicado, preservando salas e registros existentes. **Não é uma migração integral da infraestrutura.** O domínio do serviço anterior permanece no código da URL da API, mas não na barra de endereços da oficina. Não desative o serviço anterior enquanto ele estiver sendo utilizado.

As sessões de navegadores no domínio antigo não são transferidas automaticamente ao domínio GitHub. Participantes podem entrar com o mesmo código; serão identificados como novos participantes. A facilitação existente continua acessível no navegador do domínio original. Para uma nova oficina, crie a sala no endereço do GitHub.

## Uso

1. A facilitação informa nome e equipe e escolhe criar sala. Guarde o código da sala.
2. Use **Guardar meu acesso** para baixar um arquivo privado que permite retomar a sessão da facilitação em outro navegador. Não envie esse arquivo aos participantes nem o publique.
3. Compartilhe somente o endereço da oficina e o código da sala.
4. Os registros são atualizados a cada três segundos. Cada pessoa edita sua própria ficha e seus post-its; todos acompanham o que foi salvo.
5. A facilitação registra os acordos em Consolidado e exporta PDF/JSON. Os post-its dentro da apresentação são locais; os quadros colaborativos ficam na aba Quadros ao vivo.

Quem possui o código pode ler os dados da sala. A identificação por nome é autodeclarada, sem verificação de identidade. Não publique registros dos participantes neste repositório público.

## Manutenção

Instale as dependências nesta pasta com `npm ci` e execute `npm run build` após alterar `src/`. Envie também `app.js` atualizado ao repositório. A API permite a origem exata `https://lmirelle.github.io`; alterar domínio exige atualizar a permissão CORS no servidor.

## Migração futura do servidor

`servidor/worker.ts` e `servidor/schema.sql` preservam o código e o esquema para implantação em uma conta Cloudflare Workers + D1. O arquivo TOML é um exemplo, sem credenciais. Criar um banco vazio **não transfere os registros existentes**. Para migrar a infraestrutura, configure a conta de destino, exporte e importe os dados por procedimento autorizado, ajuste a URL da API em `src/Oficina.tsx`, recompile e teste duas sessões. As sessões antigas devem ser revistas/renovadas no domínio de destino. Nenhum dado real de salas, código de acesso ou token foi incluído no repositório.
