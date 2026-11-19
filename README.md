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


## Tutor com IA — versão 1.1

1. Acesse https://aistudio.google.com/apikey e crie sua chave individual, se o plano gratuito estiver disponível para sua conta/região.
2. Abra o MEDI > Configurar acesso gratuito à IA > cole a chave > Ativar IA nesta sessão.
3. Envie uma pergunta no módulo Estudar ou nos demais módulos.
4. A chave fica apenas na memória da aba e é descartada ao fechar/recarregar. A chave é enviada diretamente à API Google Gemini via HTTPS; mensagens também são enviadas ao Google.
5. **Nunca** publique uma chave no GitHub, inclua-a no código ou distribua uma única chave aos estudantes. Para implantação institucional, configure um backend seguro com limites de uso, autenticação e política de privacidade.
6. Se o serviço recusar o modelo, altere o seletor. A modalidade gratuita e os modelos disponíveis podem mudar.

O modo offline mantém roteiros e registros, mas a conversa com IA exige internet.


## Atualização 1.2 (19/11/2026)
Modelos padrão atualizados conforme erros retornados pela API Gemini em novembro de 2026. Se o modelo selecionado estiver indisponível, o app consulta `models.list` para tentar um modelo com `generateContent` disponível à chave. O service worker usa rede primeiro e cache como alternativa offline. A disponibilidade e a cota gratuita dependem da conta Google e não foram testadas com uma chave real neste pacote.
