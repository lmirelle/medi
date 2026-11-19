# MEDI — Meu Copiloto de Formação Médica

PWA estático, instalável em Android e iPhone, com seis módulos de roteiros e registros locais. **Não inclui IA generativa**. Os registros ficam no `localStorage` do navegador e podem ser exportados como TXT.

## Publicar gratuitamente no GitHub Pages

1. Crie um repositório **público** no GitHub, por exemplo `medi`.
2. Envie **o conteúdo desta pasta** para a raiz do repositório (index.html, app.js, style.css, sw.js, manifest.webmanifest e pasta icons). Não envie somente o arquivo ZIP.
3. Em **Settings → Pages → Build and deployment**, selecione **Deploy from a branch**, branch **main** e pasta **/(root)**. Salve.
4. Aguarde a publicação e abra `https://SEU-USUARIO.github.io/medi/` (o endereço exato depende do repositório).
5. Android: no Chrome, menu → **Instalar aplicativo** ou **Adicionar à tela inicial**, conforme disponível. iPhone: abra no Safari → **Compartilhar → Adicionar à Tela de Início**.
6. Teste os seis módulos, salvar, exportar, apagar e uso offline após a primeira visita.

## Limites

- GitHub Pages hospeda arquivos estáticos; não executa Python/Gradio nem oferece backend de IA.
- Não armazene dados de pacientes, informações sensíveis ou memoriais individuais identificáveis.
- Dados locais podem desaparecer se o navegador limpar armazenamento; exporte cópias.
- A disponibilidade de instalação/offline varia conforme navegador e sistema operacional.
- Este projeto não usa logotipo oficial da Afya nem afirma afiliação institucional.

Idealização e desenvolvimento pedagógico: Profa. Dra. Larissa Mirelle de Oliveira Pereira.
