# Forja · instalador

Repositório **público** de onde o app Forja se atualiza sozinho. O código do app fica em um repositório privado.

**Autor:** Cleber Alves · cleberhills@gmail.com

- `Forja.apk`: sempre a versão mais nova (Android 7.0 ou mais novo, qualquer marca e processador).
- `versao.json`: `versionCode`, `versionName` e `notas` da versão publicada. O app compara o `versionCode` com o instalado.

## Primeira instalação
Baixe o [Forja.apk](https://github.com/cleberhills/forja-instalador/raw/main/Forja.apk) pelo celular e instale (permita "instalar apps desconhecidos" para o navegador).

## Atualização no app
A partir da versão 2.3 não precisa de chave. Desde a 2.4 a atualização é obrigatória: ao abrir, o app confere o `versao.json`; se houver versão nova, trava a tela, baixa e abre a instalação (no Android 12+ instala sem confirmação quando a versão atual já foi instalada pelo próprio Forja).

Quem está na 2.2 sem chave configurada precisa baixar a 2.3 uma vez pelo link acima; depois disso as próximas chegam pelo app.

## Publicar uma versão nova
1. No repositório do código: `bash build.sh <versionCode> <versionName>` (versionCode sempre maior).
2. Aqui: troque `Forja.apk` pelo `build/Forja.apk` e atualize `versao.json` com o mesmo versionCode/versionName.
3. Commit e push na `main`. Os celulares recebem o aviso na próxima checagem.

---
© Cleber Alves · cleberhills@gmail.com
