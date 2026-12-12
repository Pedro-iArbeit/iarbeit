# iArbeit Portal — Executáveis e Instaladores

Este repositório contém **apenas os executáveis e instaladores** do iArbeit Portal,
para os clientes descarregarem e instalarem.

> ⚠️ **O código-fonte NÃO está aqui.** Vive num repositório privado.
> Este repositório é público e distribui só os artefactos compilados.

## O que vai aqui

- Instaladores do portal (ex.: `iArbeit-Portal-Setup-1.1.exe`)
- Executável compilado (Nuitka) e ficheiros de suporte do serviço
- Notas de versão de cada lançamento

Os binários grandes devem ser publicados como **Releases** do GitHub
(anexos de cada tag), não como ficheiros no repositório.

## O que NUNCA vai aqui

Código-fonte (`.py`, templates, `.js`), segredos, certificados, bases de dados
ou dados de clientes. O `.gitignore` deste repositório recusa esses ficheiros
por salvaguarda.

## Estado

Concha inicial. Os executáveis serão adicionados depois da compilação do portal
com Nuitka e da preparação da release de migração 1.1.
