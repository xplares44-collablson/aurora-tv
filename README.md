# Aurora TV

Canal privado de atualizações para Android. O código-fonte e a chave de assinatura ficam fora deste canal de distribuição.

## Instalação inicial

Baixe o APK da [última versão estável](https://github.com/xplares44-collablson/aurora-tv/releases/latest) e instale sobre a versão anterior. Não desinstale o aplicativo para atualizar.

## Atualizações no aplicativo

1. Em um dispositivo de confiança, abra https://github.com/settings/personal-access-tokens/new na conta proprietária.
2. Crie um token fine-grained por aparelho, com prazo de validade, apenas para este repositório. Em Repository permissions, escolha Contents com Read-only. Mantenha somente os metadados obrigatórios adicionais.
3. No Aurora 3.2 ou superior, abra o perfil adulto, selecione Atualizações e Configurar acesso privado. Cole o token diretamente no aplicativo. Não compartilhe o token nem o envie por mensagem.
4. Após a validação, o Aurora consulta a versão estável ao iniciar, com intervalo mínimo de seis horas após cada consulta bem-sucedida. Para consultar a qualquer momento, use Verificar agora. Uma seta no perfil indica nova versão.
5. Confirme o download, mantenha o app aberto e confirme a instalação pelo Android. Se necessário, autorize a instalação pelo Aurora. Em um aparelho perdido, revogue o token no GitHub. Remover o acesso pelo app apaga somente a cópia local.

O acesso é por aparelho e não exige cadastro de usuário no Aurora. Somente configure em aparelhos de confiança. O token pode ler todo o conteúdo deste repositório. Não armazene segredos aqui.

## Publicação

Crie uma release estável com tag vMAIOR.MENOR, notas e o anexo AuroraTV-MAIOR.MENOR.apk. Exemplo para a próxima versão — v3.3 e AuroraTV-3.3.apk. Marque como latest. Use o mesmo pacote tv.aurora.cinema, o mesmo certificado e um versionCode maior. O Aurora confere o tamanho, o SHA-256 fornecido pelo GitHub, o pacote, a assinatura e o avanço do código de versão antes de abrir o instalador.
