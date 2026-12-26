# Kanban de Desenvolvimento de Jogos

Quadro Kanban dos projetos do Jonathan — **ANIMAGI, Mad-Dodge, SocietyLab, NoFreeSample, HALEL 3D e QwenLab** — em **um único arquivo HTML**, sem servidor e sem instalação. Os cartões iniciais refletem o estado registrado no cofre Obsidian (`obsidian-vault-Whopp`).

## Como abrir

1. Clone este repositório (GitHub Desktop: **File → Clone repository → kanban-jogos**), ou baixe o ZIP pelo botão verde **Code → Download ZIP** e extraia.
2. Abra o arquivo **`index.html`** no navegador (duplo clique).

## Como funciona

- Projetos na parte de cima; colunas: **Backlog, Design, Em produção, Em teste, Pronto**.
- **Arrastar** o cartão move entre colunas; clicar no cartão abre a edição (título, descrição, tipo, prioridade, tamanho, responsável e coluna).
- **+ Novo cartão** no fim de cada coluna; **duplo clique** no nome da coluna renomeia; **duplo clique** numa aba de projeto exclui o projeto.
- Os dados ficam salvos no **navegador** (localStorage), neste computador.
- **Exportar JSON** salva uma cópia de segurança do quadro inteiro; **Importar JSON** restaura.
- **Restaurar inicial** volta ao quadro de fábrica (apaga as alterações locais).

## Atualizações

A Muse mantém este repositório: melhorias no quadro são publicadas aqui como novos commits.
Para receber: GitHub Desktop → **Fetch origin → Pull origin**, e recarregar a página.

> Atenção: as edições de cartões vivem no navegador de cada computador — elas **não** sobem pro GitHub sozinhas. Pra levar o quadro de um PC pra outro, use **Exportar JSON** num e **Importar JSON** no outro.
