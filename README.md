# Forja · instalador

Repositório **privado** que o app usa para se atualizar sozinho. O código fica em `cleberhills/forja`.

- `Forja.apk`: sempre a versão mais nova (Android 7.0 ou mais novo, qualquer marca e processador).
- `versao.json`: `versionCode`, `versionName` e `notas` da versão publicada. O app compara o `versionCode` com o instalado.

## Primeira instalação
Baixe [Forja.apk](Forja.apk) logado no GitHub pelo celular e instale (permita "instalar apps desconhecidos" para o navegador).

## Atualização no app
Em **Início › Ajustar plano › Atualizações › Configurar chave**, cole um token do GitHub:
Settings › Developer settings › Fine-grained tokens › Generate new token, **Repository access: só forja-instalador**, **Permissions: Contents: Read-only**.
A chave fica só no celular. Depois o app checa sozinho (a cada 6 horas, ao abrir) e mostra "Nova versão" na tela inicial.

## Publicar uma versão nova
1. No repositório do código: `bash build.sh <versionCode> <versionName>` (versionCode sempre maior).
2. Aqui: troque `Forja.apk` pelo `build/Forja.apk` e atualize `versao.json` com o mesmo versionCode/versionName.
3. Commit e push. Os celulares recebem o aviso na próxima checagem.
