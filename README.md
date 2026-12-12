# Meu Lineup · Festival Submundo 808’26

Monte o seu roteiro do festival: escolha os DJs dos 4 palcos, resolva conflitos de horário, junte com o roteiro dos amigos e gere um **papel de parede** com o seu lineup.

> **Projeto de fã, sem vínculo oficial.** Este site não foi criado, apoiado ou endossado pelo festival, pelos organizadores, artistas ou patrocinadores. Horários e programação podem mudar: confira sempre os canais oficiais.

**Site:** https://sala54r.github.io/MEU-LINE-808/ · **Versão atual:** v1.3.1

---

## O que dá para fazer

- Escolher DJs por lista (com filtro por palco e busca) ou direto na **grade de palcos**.
- Ver conflitos de horário e resolver: **ver um pouco de cada** (você define a hora da troca, em grupos de 2 ou mais DJs) ou **escolher só um**.
- **Exportar** o roteiro em texto e **importar** o de amigos para ver todos lado a lado.
- Gerar o **papel de parede** (1080×2340) com a lista abaixo da área do relógio, pensado para a tela de bloqueio.
- Tutorial guiado ("Como usar") e uso confortável no celular.

Tudo roda no navegador. O site não tem servidor próprio e não coleta dados: seus DJs marcados ficam salvos apenas no seu navegador (`localStorage`). As fontes vêm do Google Fonts.

---

## Licença e uso: **todos os direitos reservados**

© 2026 Thaimerson ([@thaimerso](https://www.instagram.com/thaimerso/)). Veja o arquivo [`LICENSE`](./LICENSE).

Este projeto **não é código aberto**. O código está visível apenas para o site funcionar e para consulta.

### Permitido, sem pedir nada
- Usar o site e compartilhar o link.
- Ler o código para estudo pessoal.

### Exige autorização **por escrito** do autor
- Copiar, clonar ou fazer *fork* para publicar, hospedar ou distribuir (no todo ou em parte).
- Modificar, adaptar ou criar versões derivadas.
- Reutilizar código, design, identidade visual ou textos em outros sites, apps, eventos ou produtos, comerciais ou não.
- Vender, sublicenciar ou redistribuir.
- Remover ou alterar créditos e avisos de direitos autorais.
- Usar o nome do projeto ou do autor sugerindo vínculo ou apoio.

Isso vale para qualquer pessoa ou organização, **inclusive organizadores de eventos e empresas**.

### Como pedir autorização
Envie uma mensagem para **[@thaimerso no Instagram](https://www.instagram.com/thaimerso/)** com:

1. Quem é você (ou qual organização) e como te encontrar.
2. Para qual evento ou finalidade seria o uso.
3. Onde seria hospedado (endereço do site).
4. Se há uso comercial (venda, patrocínio, anúncios) ou não.
5. O que você pretende alterar (nomes, palcos, cores, visual).

A autorização é dada caso a caso, por escrito (uma resposta por mensagem vale), e pode ter prazo, finalidade e condições.

### Condições comuns quando houver autorização
- Manter o crédito ao autor e o link para o perfil.
- Manter o aviso de "projeto de fã, sem vínculo oficial" quando não for um site oficial.
- Usar somente nomes, marcas e programações que você tenha direito de usar.
- Não sublicenciar nem repassar a terceiros.
- Usar apenas para a finalidade combinada.

### Marcas e conteúdo de terceiros
Nomes do festival, artistas, palcos, marcas e a programação pertencem aos seus respectivos donos e **não** são licenciados por este repositório.

---

## Para quem mantém o site

**Arquivos**

| Arquivo | Para quê |
|---|---|
| `index.html` | O site inteiro (HTML, CSS e JavaScript em um arquivo só) |
| `capa.png` | Imagem de prévia para redes sociais (1200×630) |
| `README.md` | Este documento |
| `LICENSE` | Licença proprietária |

**Publicar (GitHub Pages):** *Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)`*. Marque **Enforce HTTPS**.

**Trocar o endereço das metatags:** no `index.html`, substitua `https://sala54r.github.io/MEU-LINE-808/` pelo endereço real (4 ocorrências).

**Eventos:** os dados (nome, data, palcos, cores e line-up) ficam no bloco `EVENTS`, no começo do script. Com 2 ou mais eventos aparece um seletor no topo, e cada evento tem link direto em `/#id-do-evento`.

---

## Histórico

- **v1.3** · eventos configuráveis, seletor de evento, rodapé com direitos e Instagram
- **v1.2** · grupos de conflito (2+ DJs), "escolher um", lista com altura uniforme, ícone de conflito
- **v1.1** · tutorial guiado, tags de palco, papel de parede com tag vertical
- **v1.0** · grade de palcos, papel de parede, amigos e exportação, versão mobile
- **v0** · primeira versão: lista de DJs e linha do tempo

## Contato

Instagram: [@thaimerso](https://www.instagram.com/thaimerso/)
