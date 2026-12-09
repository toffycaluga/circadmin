# CircAdmin

Aplicación web **Ruby on Rails** para la administración de compañías circenses: usuarios y roles, localidades, ingresos y egresos, planillas de pago y documentos, con suscripciones de pago.

> **Estado:** proyecto activo en desarrollo, sin demo pública. Último trabajo en este repositorio: enero de 2026. El foco es el código, la arquitectura y la lógica de negocio.

## Problema que resuelve

Muchas compañías pequeñas llevan sus finanzas en papel o planillas sueltas, sin visibilidad por localidad ni por período. CircAdmin centraliza los registros y los asocia a la localidad correspondiente para facilitar el control del día a día.

## Funcionalidades implementadas

Verificadas contra el código (`app/models`, `app/controllers`):

- Autenticación con **Devise** e invitaciones de usuarios (`devise_invitable`).
- Autorización con **CanCanCan** y roles por compañía (`owner`, entre otros), definida en `app/models/ability.rb`.
- Compañías (`circus`), usuarios por compañía y **localidades**.
- Registro de **transacciones** (ingresos y egresos) con exportación a **PDF** (Prawn) y a **Excel** (caxlsx).
- **Planillas de pago** (`payrolls`, `payroll_items`) y **documentos**.
- Notificaciones, invitaciones y perfiles de usuario.
- **Suscripciones y facturación** con Stripe, incluido el webhook correspondiente.
- Interfaz en **español, inglés y portugués** (archivos de `config/locales`).
- Gráficos con Chartkick y Groupdate; paginación con Pagy.

## Stack

| Capa | Tecnología |
|---|---|
| Backend | Ruby 3.4.3 · Rails 8.0 |
| Base de datos | PostgreSQL |
| Frontend | ERB · Turbo · Stimulus · Importmap · Bootstrap 5 (SCSS) |
| Autenticación y permisos | Devise · CanCanCan |
| Archivos | AWS S3 (`aws-sdk-s3`) |
| Pagos | Stripe |
| Jobs / caché / cable | Solid Queue · Solid Cache · Solid Cable |
| Despliegue | Kamal (configurado en el proyecto) |

## Arquitectura

MVC de Rails con modelos de dominio explícitos (`Circus`, `CircusUser`, `Locality`, `Transaction`, `Payroll`, `Subscription`, entre otros). La autorización se centraliza en `Ability`, y los pagos entran por un controlador de webhooks aparte.

## Instalación y ejecución local

Requisitos: Ruby 3.4.3 y PostgreSQL.

```bash
git clone https://github.com/toffycaluga/circadmin.git
cd circadmin
bundle install
bin/rails db:create db:migrate
bin/rails server
```

La aplicación necesita sus propias credenciales (Rails credentials / variables de entorno) para S3 y Stripe. **No se incluyen en el repositorio**: `config/master.key` no está versionado.

## Testing

El repositorio incluye 97 archivos de especificaciones **RSpec** (`spec/`: modelos, requests, vistas, sistema, etc.) y la estructura base de Minitest de Rails (sin pruebas Minitest).

```bash
bin/rails db:test:prepare
bundle exec rspec
```

> No se publica un porcentaje de cobertura.

## CI

GitHub Actions (`.github/workflows`) ejecuta Brakeman, auditoría de dependencias JavaScript, Rubocop y `bin/rails db:test:prepare test test:system`.

## Limitaciones conocidas

- La CI ejecuta `rails test` (Minitest); **las especificaciones RSpec no se ejecutan en la CI actual**.
- Sin demo pública ni capturas incluidas en el repositorio.
- Requiere credenciales externas (S3, Stripe) para el flujo completo.
- Sin licencia explícita.

## Autor

**Abraham Lillo** · [LinkedIn](https://www.linkedin.com/in/abraham-lillo-lillo/) · [Portafolio](https://toffycaluga-portfolio.cirxoft.app/)
