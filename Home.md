
## Como rodar localmente

```bash
# clonar o repositório
git clone https://github.com/juliastrobel/Projeto_Final_Hackathon_Engenharia_de_Software.git
cd Projeto_Final_Hackathon_Engenharia_de_Software

# criar e ativar o ambiente virtual
python3 -m venv venv
source venv/bin/activate

# instalar as dependências
pip install -r requirements.txt

# configurar as variáveis de ambiente
cp .env.example .env
# preencher o .env com os valores reais

# rodar a aplicação
uvicorn app.main:app --reload
```

Acesse `http://localhost:8000` no navegador.