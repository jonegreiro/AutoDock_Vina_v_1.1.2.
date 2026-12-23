# Pipeline de *Docking* Molecular com AutoDock Vina 1.1.2

[English](README.md) | **Português**

Pipeline de *docking* molecular em nuvem que roda inteiramente no Google Colab, criado para o ensino de química computacional e desenho de fármacos assistido por computador, sem instalação local de software e sem necessidade de computador de alto desempenho.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jonegreiro/AutoDock_Vina_v_1.1.2./blob/main/Pipeline_do_Autodock_Vina_1_1_2.ipynb)
**Notebook em português:** `Pipeline_do_Autodock_Vina_1_1_2.ipynb`

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jonegreiro/AutoDock_Vina_v_1.1.2./blob/main/Pipeline_AutoDock_Vina_1_1_2_EN.ipynb)
**Notebook em inglês:** `Pipeline_AutoDock_Vina_1_1_2_EN.ipynb`

## O que o pipeline faz

A partir de uma estrutura proteica do Protein Data Bank (PDB), o notebook guia o usuário por todo o fluxo de *docking*:

1. **Preparação do alvo** – baixar a estrutura do PDB, visualizá-la de forma interativa (py3Dmol), remover resíduos não proteicos e extrair as cadeias individuais do receptor.
2. **Parametrização do receptor** – adicionar hidrogênios polares e atribuir cargas em pH definido com o PDB2PQR e gerar o arquivo PDBQT do receptor com o MGLTools (cargas de Gasteiger).
3. **Extração do ligante co-cristalizado** – extrair o ligante de referência e convertê-lo para PDBQT em pH definido com o Open Babel.
4. **Definição do espaço de busca** – gerar o arquivo de configuração do AutoDock Vina (`conf.txt`) centrado nas coordenadas do ligante co-cristalizado, com exaustividade e número de modos definidos pelo usuário.
5. **Validação por re-*docking*** – realizar o re-*docking* do ligante co-cristalizado com o AutoDock Vina 1.1.2, extrair as poses preditas e calcular o RMSD em relação à pose cristalográfica (valores abaixo de 2,0 Å indicam protocolo validado).
6. **Preparação de ligantes a partir de SMILES** – converter códigos SMILES em estruturas 3D (Open Babel, minimização com GAFF) e depois para PDBQT no pH de trabalho.
7. ***Docking*** – executar o AutoDock Vina para os ligantes preparados e salvar entradas, poses e logs, com opção de arquivar os resultados no Google Drive.

## Requisitos

- Conta Google para executar o notebook no Google Colab (a versão gratuita é suficiente).
- Nenhuma instalação local: Biopython, py3Dmol, PDB2PQR, RDKit, Open Babel, MGLTools e AutoDock Vina 1.1.2 são instalados automaticamente no ambiente do Colab.
- Um ID PDB do alvo de interesse ou arquivos próprios de receptor/ligante.

## Conteúdo do repositório

| Arquivo | Descrição |
| --- | --- |
| `Pipeline_AutoDock_Vina_1_1_2_EN.ipynb` | Versão em inglês do pipeline no Colab |
| `Pipeline_do_Autodock_Vina_1_1_2.ipynb` | Versão em português do pipeline no Colab |
| `Atividade 1 (PDB).pdf` | Atividade guiada 1 – explorando o Protein Data Bank (português) |
| `Atividade 2 - Pipeline de docking molecular.pdf` | Atividade guiada 2 – o pipeline de *docking* molecular (português) |
| `Atividade 3 - Manipulando a ferramenta de desenho de estruturas químicas.pdf` | Atividade guiada 3 – ferramentas de desenho de estruturas químicas (português) |
| `Atividade 4 - Explorando o servidor da web SwissADME^.pdf` | Atividade guiada 4 – o servidor web SwissADME (português) |
| `Activity 1 (PDB).pdf` | Atividade guiada 1 – explorando o Protein Data Bank (inglês) |
| `Activity 2 - Molecular docking pipeline.pdf` | Atividade guiada 2 – o pipeline de *docking* molecular (inglês) |
| `Activity 3 - Chemical structure drawing tools.pdf` | Atividade guiada 3 – ferramentas de desenho de estruturas químicas (inglês) |
| `Activity 4 - Exploring the SwissADME web server.pdf` | Atividade guiada 4 – o servidor web SwissADME (inglês) |
| `Docking_*.rar` | Exemplos de resultados de *docking* para alvos COX (1EQG, 1PXX, 3KK6, 5F1A, 5IKR) |

## Como citar

Negreiro, J. M. *Molecular Docking Pipeline with AutoDock Vina 1.1.2* (Version 1.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25579354

## Licença

Este projeto é distribuído sob a licença MIT – veja o arquivo [LICENSE](LICENSE). As ferramentas de terceiros instaladas pelo notebook permanecem sob suas próprias licenças.

## Suporte

Dúvidas ou relato de erros: abra uma issue neste repositório.
