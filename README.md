## Estrutura de Projeto EJEM
Desafio específico do PDC

# Estrutura de Pastas

    Estrutura-de-Projeto-EJEM/
    ├── backend/                  # DRF
    │   ├── config/               # Configurações centrais (settings.py, urls.py, wsgi/asgi, tanto faz)
    │   ├── apps/
    │   │   ├── users/            # Autenticação, perfis e permissões
    │   │   └── core/             # Regras de negócio principais (models, serializers, views, urls e outras coisas)
    │   ├── manage.py
    │   └── requirements.txt
    ├── frontend/                 # Next.js (React)
    │   ├── src/
    │   │   ├── app/              # Rotas e páginas
    │   │   ├── components/       # Componentes reutilizáveis de interface
    │   │   ├── services/         # Chamadas HTTP para a API do DRF
    │   │   └── types/            # Tipagens TypeScript
    │   └── package.json
    ├── docs/                     # Contratos de API, setup local e manuais de uso
    ├── .env.example              # Modelo de variáveis de ambiente (pra saberem as chaves que eles precisam e colocarem depois no .env)
    ├── .gitignore
    └── README.md

# Responsabilidade de Cada Parte
    
    backend/ (Django REST Framework + Supabase): concentra regras de negócio, validações críticas, autenticação/autorização, serializers, endpoints REST e conexão com o banco PostgreSQL no Supabase.

    frontend/ (Next.js / React): cuida da interface, navegação entre rotas, formulários, estados de tela e consumo da API via services/, sem concentrar regra de negócio sensível nem credenciais.

    docs/, .env.example e README.md: reúnem contratos de API, instruções de instalação/execução, variáveis de ambiente necessárias e documentação para passagem de bastão e entrega final.

# Como rodar localmente

    1. Variáveis de ambiente
        Na raiz do projeto (e em backend/ ou frontend/, conforme o padrão definido):
        cp .env.example .env
    2. Back-end (Django REST Framework)
        cd backend
        python -m venv venv
        source venv/bin/activate  # No Windows: venv\Scripts\activate
        pip install -r requirements.txt
        python manage.py migrate
        python manage.py runserver
    3. Front-end (Next.js)
        cd frontend
        npm install
        npm run dev

# Padrões e Organização da Equipe

    Separação de camadas: lógica de negócio e acesso ao banco ficam no backend/; componentes visuais e consumo de endpoints ficam no frontend/.

    Contratos de API: alterações em rotas, campos de requisição ou respostas devem ser alinhadas entre back-end e front-end e registradas em docs/.

    Versionamento e revisão: alterações entram por branches/PRs revisados antes da branch principal, mantendo .env.example e docs/ atualizados conforme o projeto avança.

    Deploy e entrega: front-end/web e back-end seguem o fluxo de deploy configurado para o projeto (ex.: Vercel/Render e Supabase), acompanhados de manuais, documentação do código e treinamento na implementação.
