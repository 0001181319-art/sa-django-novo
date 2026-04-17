# sa-django-novo

# Sistema de Gestão de Projetos - Desafio Fullstack Django

Sistema web e API REST para gerenciamento de projetos, tarefas e tags, construído com Django e Django Rest Framework.

## Tecnologias Utilizadas
* Python 3
* Django
* Django Rest Framework
* Bootstrap 5
* SQLite (padrão)

## Como rodar o projeto localmente

1. Clone este repositório:
`git clone [URL_DO_SEU_REPOSITORIO]`

2. Crie e ative o ambiente virtual:
`python -m venv venv`
`source venv/bin/activate` (Linux/Mac) ou `venv\Scripts\activate` (Windows)

3. Instale as dependências:
`pip install -r requirements.txt`

4. Execute as migrações do banco de dados:
`python manage.py migrate`

5. Crie um superusuário para testar a aplicação:
`python manage.py createsuperuser`

6. Inicie o servidor:
`python manage.py runserver`

Acesse `http://localhost:8000` para a interface web ou `http://localhost:8000/api/` para a API.
