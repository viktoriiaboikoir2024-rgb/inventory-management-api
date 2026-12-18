# Лабораторна робота 1. Розгортання Inventory Management API в AWS

REST API для обліку товарів на **FastAPI** з базою **PostgreSQL**. Застосунок запакований у Docker, інфраструктура AWS описана в Terraform, а після кожного push у `main` GitHub Actions автоматично збирає й розгортає нову версію.

**Публічна адреса:** http://inventory-alb-1671388320.eu-north-1.elb.amazonaws.com
**Swagger UI:** http://inventory-alb-1671388320.eu-north-1.elb.amazonaws.com/docs

> Після захисту ресурси видаляються командою `terraform destroy`, тому адреса може бути недоступна.

## Технології
| Компонент | Реалізація |
|---|---|
| API | FastAPI (Python), SQLAlchemy, Pydantic |
| База даних | PostgreSQL 16 в Amazon RDS |
| Контейнер | Docker, Docker Compose |
| Інфраструктура | Terraform |
| Реєстр образів | Amazon ECR |
| Запуск контейнера | Amazon ECS Fargate |
| Вхідний трафік | Application Load Balancer |
| Секрети | AWS Secrets Manager |
| Логи | CloudWatch Logs |
| CI/CD | GitHub Actions + OIDC |

Регіон AWS: `eu-north-1`.

## API
| Метод | Endpoint | Опис |
|---|---|---|
| GET | `/health` | Перевірка стану сервісу |
| GET | `/items` | Список товарів |
| POST | `/items` | Створити товар |
| GET | `/items/{item_id}` | Товар за ID |
| PUT | `/items/{item_id}` | Оновити товар |

Приклад тіла запиту:
```json
{
  "name": "Test Laptop",
  "category": "Electronics",
  "quantity": 5,
  "price": 1200
}
```
Повна документація доступна в Swagger UI за адресою `/docs`.

## Архітектура
```
Клієнт → ALB (порт 80) → Target Group → ECS Fargate (порт 8000) → RDS PostgreSQL
```
- **ALB** у публічних підмережах приймає весь вхідний трафік; health check перевіряє `/health`.
- **Security Groups:** ALB приймає порт 80 з інтернету; застосунок приймає порт 8000 лише від ALB; база приймає порт 5432 лише від security group застосунку.
- **RDS** розміщена в приватних підмережах, без публічного доступу, шифрування сховища увімкнено.
- **Рядок підключення** `DATABASE_URL` зберігається в Secrets Manager і передається контейнеру через ECS; у коді та репозиторії паролів немає.
- Логи контейнера надходять у CloudWatch (група `/ecs/inventory-api`).

## Docker
- Базовий образ `python:3.12-slim` з фіксованою версією.
- Залежності встановлюються окремим шаром до копіювання коду.
- Процес працює від непривілейованого користувача `appuser`, не від root.

### Локальний запуск
```bash
docker compose up -d --build
```
Compose піднімає API та PostgreSQL. Дані бази зберігаються у named volume `postgres_data` і переживають `docker compose down`.

## Розгортання в AWS (Terraform)
```bash
cd terraform
terraform init
terraform plan
terraform apply
```
Видалення всіх ресурсів:
```bash
terraform destroy
```
Секрети задаються через `terraform.tfvars` (файл у `.gitignore`), state-файл у репозиторій не комітиться.

## CI/CD
Workflow `docker-publish.yml` запускається після push у `main`:
1. Отримує тимчасові AWS-credentials через **OIDC** та IAM-роль (без збережених access keys).
2. Збирає Docker-образ і публікує його в ECR з тегом, що дорівнює хешу коміту (`github.sha`).
3. Реєструє нову ревізію Task Definition із новим образом.
4. Оновлює ECS service та чекає, поки деплой стабілізується.

## Структура проєкту
```
.
├── .github/workflows/   # GitHub Actions (docker-publish.yml)
├── app/
│   ├── main.py          # маршрути FastAPI
│   ├── database.py      # підключення до PostgreSQL
│   ├── models.py        # SQLAlchemy-моделі
│   └── schemas.py       # Pydantic-схеми
├── terraform/           # інфраструктура AWS
├── Dockerfile
├── compose.yaml
└── requirements.txt
```
