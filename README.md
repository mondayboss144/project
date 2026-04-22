boss-medsecure-ai/
│
├── README.md
├── LICENSE
├── .gitignore
├── docker-compose.yml
├── .env.example
│
├── docs/                         # Documentation (very important)
│   ├── architecture/
│   │   ├── system-architecture.png
│   │   ├── data-flow.png
│   │   ├── security-architecture.png
│   │   ├── fraud-detection.png
│   │   ├── sync-engine.png
│   │   └── deployment.png
│   │
│   ├── api/
│   │   └── openapi.yaml
│   │
│   └── setup-guide.md
│
├── frontend/                     # React PWA (Offline-first UI)
│   ├── public/
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   ├── patients/
│   │   │   ├── encounters/
│   │   │   ├── billing/
│   │   │   ├── labs/
│   │   │   └── fraud-alerts/
│   │   │
│   │   ├── services/             # API calls
│   │   ├── hooks/
│   │   ├── utils/
│   │   ├── offline/              # offline queue logic
│   │   └── config/
│   │
│   ├── package.json
│   └── vite.config.ts
│
├── backend/                      # Django Backend (Cloud + Local)
│   ├── manage.py
│   ├── requirements.txt
│   │
│   ├── core/
│   │   ├── settings/
│   │   ├── urls.py
│   │   └── wsgi.py
│   │
│   ├── apps/                     # Modular apps
│   │   ├── users/
│   │   ├── patients/
│   │   ├── encounters/
│   │   ├── billing/
│   │   ├── labs/
│   │   ├── audit/
│   │   ├── sync/
│   │   └── fraud/
│   │
│   ├── common/                   # Shared utilities
│   └── scripts/
│
├── local-server/                 # Offline Edge Backend
│   ├── app/
│   │   ├── main.py
│   │   ├── database/
│   │   │   └── sqlite.db
│   │   ├── models/
│   │   ├── services/
│   │   ├── sync/
│   │   └── security/
│   │
│   ├── requirements.txt
│   └── Dockerfile
│
├── ai-engine/                   # Fraud Detection System
│   ├── models/
│   ├── training/
│   ├── inference/
│   ├── pipelines/
│   ├── notebooks/
│   ├── mlflow/
│   └── requirements.txt
│
├── infrastructure/              # DevOps & Cloud Setup
│   ├── docker/
│   │   ├── backend.Dockerfile
│   │   ├── frontend.Dockerfile
│   │   └── nginx.conf
│   │
│   ├── terraform/               # Azure Infrastructure as Code
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   │
│   └── ci-cd/
│       └── github-actions.yml
│
├── scripts/                     # Utility scripts
│   ├── seed_data.py
│   ├── migrate.sh
│   └── backup.sh
│
└── tests/                       # System-wide tests
    ├── backend/
    ├── frontend/
    └── integration/# project
