# Projeto FR - Pipeline Automatizado de IA Para Detecção de Fraudes em Transações Financeiras Imobiliárias

# Instale o Docker Desktop.

# Abra o terminal ou prompt de comando, navegue até a pasta com os arquivos e execute o comando abaixo para criar um ambiente virtual:

conda create --name jcengfinp5 python=3.12

# Ative o ambiente:

conda activate jcengfinp5 (ou: source activate jcengfinp5)

# Instale o pip e as dependências:

conda install pip
pip install -r requirements.txt 

# Abra o terminal ou prompt de comando, navegue até a pasta onde estão os arquivos e execute o pipeline assim:

python ProjetoFR-05-Executa-Pipeline.py

# Use os comandos abaixo para desativar o ambiente virtual e remover o ambiente (opcional):

conda deactivate
conda remove --name jcengfinp5 --all

