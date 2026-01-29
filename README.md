## CI/CD пайплайн с GitLab Runner в Kubernetes
- Проект по настройке полноценного CI/CD пайплайна с GitLab Runner в Kubernetes-кластере для автоматической сборки, тестирования и деплоя микросервисов.

## 🛠️ Использованные технологии
- GitLab CI/CD - система непрерывной интеграции и доставки

- GitLab Runner в Kubernetes - запуск пайплайнов в k8s кластере

- Helm - установка GitLab Runner через чарт

- Kubernetes Secrets - безопасное хранение токенов и конфиденциальных данных

- Newman - автоматическое тестирование API через Postman коллекции

- Maven - сборка Java-приложений

- Docker & Kaniko - безопасная сборка Docker-образов без Docker daemon

- Multi-stage pipelines - этапы build, test, staging

- Feature-branch workflow - автоматизация для feature-веток

📊 Полный отчет
Подробное описание выполнения всех задач с кодом, командами и результатами: src/REPORT.md
