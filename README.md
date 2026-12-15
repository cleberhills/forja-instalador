# Forja · instalador

Repositório **público** de onde o app Forja se atualiza sozinho. O código do app fica em um repositório privado.

**Autor:** Cleber Alves · cleberhills@gmail.com

- `Forja.apk`: sempre a versão mais nova (Android 7.0 ou mais novo, qualquer marca e processador).
- `versao.json`: `versionCode`, `versionName` e `notas` da versão publicada. O app compara o `versionCode` com o instalado.

## Primeira instalação
Baixe o [Forja.apk](https://github.com/cleberhills/forja-instalador/raw/main/Forja.apk) pelo celular e instale (permita "instalar apps desconhecidos" para o navegador).

## Atualização no app
A partir da versão 2.3 não precisa de chave: o app checa sozinho ao abrir (a cada 6 horas), mostra "Nova versão" na tela inicial e instala por cima, sem perder seus dados. Também dá para procurar na hora em **Início › Ajustar plano › Atualizações**.

Quem está na 2.2 sem chave configurada precisa baixar a 2.3 uma vez pelo link acima; depois disso as próximas chegam pelo app.

## Publicar uma versão nova
1. No repositório do código: `bash build.sh <versionCode> <versionName>` (versionCode sempre maior).
2. Aqui: troque `Forja.apk` pelo `build/Forja.apk` e atualize `versao.json` com o mesmo versionCode/versionName.
3. Commit e push na `main`. Os celulares recebem o aviso na próxima checagem.

---
© Cleber Alves · cleberhills@gmail.com
