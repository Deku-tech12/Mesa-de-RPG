# Mesa de RPG

Projeto web empacotado para gerar um APK Android usando GitHub Actions e Capacitor.

## Como gerar o APK

1. Crie um repositório no GitHub.
2. Envie o conteúdo desta pasta para a raiz do repositório, mantendo a pasta `.github/workflows`.
3. Abra a aba **Actions** do repositório.
4. Se necessário, selecione o workflow **Gerar APK** e clique em **Run workflow**.
5. Quando terminar, abra a execução concluída e baixe o artefato **Mesa-de-RPG-APK**.
6. Dentro do ZIP baixado estará o arquivo `app-debug.apk`.

O workflow também inicia automaticamente quando houver um push para `main` ou `master`.

## Observação

Este é um APK de depuração (`debug`), adequado para instalação e testes. Não é uma versão assinada para publicação na Play Store.

O Mestre de IA do HTML usa uma chave da API Anthropic informada no próprio aparelho. O APK não inclui uma chave de API.
