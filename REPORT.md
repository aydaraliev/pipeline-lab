# Отчёт по ДЗ_3_Модуль_2: Сквозной CI/CD-пайплайн (`pipeline-lab`)

**Репозиторий:** https://github.com/aydaraliev/pipeline-lab  
**GHCR-пакет (public):** https://github.com/aydaraliev/pipeline-lab/pkgs/container/pipeline-lab  
**Цепочка:** `git push` → GitHub Actions (`lint-test` → `docker` [Buildx GHA cache + Trivy + GHCR push] → `smoke`) → JFrog Container Registry (`docker-ghcr` → `docker` → `docker-staging-local` → `docker-release-local`) → `docker compose -f docker-compose.deploy.yml up -d`

---

## Занятие 1. Сквозной пайплайн

### Шаг 0. Подготовка
Создал публичный репозиторий `pipeline-lab` и выложил стартовый код. Поднял JFrog Container Registry (JCR) и PostgreSQL (`docker compose up -d`), health-endpoint `http://localhost:8082/router/api/v1/system/health` ответил `HTTP 200`, все сервисы `HEALTHY`. Настроил `jf` CLI (`jf rt ping` вернул `OK`) и Docker-репозитории: remote `docker-ghcr` и virtual `docker`.

![Репозиторий pipeline-lab на GitHub](screenshots/lesson1-step0-repo.png)

### Шаг 1. Локальный прогон
```text
All checks passed!
app/tests/test_app.py::test_index_returns_200 PASSED                     [ 33%]
app/tests/test_app.py::test_index_contains_version PASSED                [ 66%]
app/tests/test_app.py::test_health_is_ok PASSED                          [100%]
============================== 3 passed in 0.08s ===============================
```

### Шаг 2. Первый workflow (`lint-test`)
Первый прогон `lint-test` зелёный.

![Зелёный прогон lint-test](screenshots/lesson1-step2-lint-test.png)

### Шаг 3–4. Сборка Docker-образа и сканирование Trivy (`CRITICAL`)
- До исправления: в базовом образе `python:3.8-slim` нашлись CRITICAL CVE (`openssl`, `perl-base`, `zlib1g` / `CVE-2023-45853`), Trivy завершился с `exit code 1`.
- После исправления: обновил базовый образ до `python:3.12-slim`, прогон зелёный.

![Упавший прогон Trivy](screenshots/lesson1-step4-trivy-fail.png)

![Зелёный прогон после обновления базового образа](screenshots/lesson1-step4-trivy-fixed.png)

### Шаг 5. Публикация в GHCR
Пакет `pipeline-lab` опубликован с тегами `<sha>` и `latest`, видимость поменял на `public`.

![Страница пакета pipeline-lab в GHCR](screenshots/lesson1-step5-ghcr.png)

### Шаг 6–7. JCR перед деплоем и локальный запуск
```text
$ docker pull localhost:8081/docker/aydaraliev/pipeline-lab:latest
Digest: sha256:3459c76911f0dfeeed7b655bdbe4da5ad4a8eca094fc2ef7a9724eb6eacc3f83
Status: Image is up to date for localhost:8081/docker/aydaraliev/pipeline-lab:latest

$ curl http://localhost:8080/health
{"status":"ok"}

$ curl http://localhost:8080
{"service":"demo-app","version":"1e700c25f74a95d5639851d960c8288530daed20"}

$ docker compose -f docker-compose.deploy.yml ps
NAME       IMAGE                                                  COMMAND                  SERVICE   CREATED          STATUS         PORTS
demo-app   localhost:8081/docker/aydaraliev/pipeline-lab:latest   "python -m flask --a…"   app       12 seconds ago   Up 2 seconds   0.0.0.0:8080->8000/tcp, [::]:8080->8000/tcp
```

---

## Занятие 2. Задания task01–task08

### Задание 1 (`task01-cache`). Кэширование pip и Docker-слоёв
В `.github/workflows/ci.yml` добавил кэш `pip` в `actions/setup-python@v5` и Buildx-кэш `type=gha` для слоёв Docker:

```yaml
- uses: actions/setup-python@v5
  with:
    python-version: "3.12"
    cache: "pip"
    cache-dependency-path: app/requirements-dev.txt
...
- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3

- name: Build image (with GHA cache)
  uses: docker/build-push-action@v6
  with:
    context: app
    load: true
    push: false
    build-args: APP_VERSION=${{ steps.ver.outputs.version }}
    tags: ${{ steps.tag.outputs.scan_tag }}
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

| Прогон | `pip install` | `Build image` | Вся джоба `docker` |
| --- | --- | --- | --- |
| Без GHA-кэша | 7 с | 7 с | 41 с |
| Run 1, кэш прогревается | 3 с | 18 с | 1 м 11 с |
| Run 2, кэш тёплый | 3 с | 6 с (в 3 раза быстрее) | 47 с |

![Джоба docker при первом прогоне (холодный кэш)](screenshots/lesson2-task01-before-cache.png)

![Джоба docker при втором прогоне (тёплый кэш)](screenshots/lesson2-task01-after-cache.png)

**Почему второй прогон быстрее:** слои образа и пакеты `pip` берутся из кэша GitHub Actions (`type=gha`). Неизменённые слои не пересобираются, зависимости заново не скачиваются.

**Почему пуш через `docker/build-push-action@v6` с `push: true`:** он логинится через `GITHUB_TOKEN`, берёт уже собранные слои из кэша (секунды) и запускается только после успешного шага Trivy.

---

### Задание 2 (`task02-tag-version`). Версия из git-тега
В `.github/workflows/ci.yml` добавил триггер `tags: ["v*"]`, вычисление `APP_VERSION` и `docker/metadata-action@v5`:

```yaml
on:
  push:
    branches: [main]
    tags: ["v*"]
...
- name: Resolve app version
  id: ver
  run: |
    if [[ "${{ github.ref_type }}" == "tag" ]]; then
      echo "version=${GITHUB_REF_NAME#v}" >> "$GITHUB_OUTPUT"
    else
      echo "version=${GITHUB_SHA}" >> "$GITHUB_OUTPUT"
    fi

- name: Extract Docker metadata
  id: meta
  uses: docker/metadata-action@v5
  with:
    images: ghcr.io/aydaraliev/pipeline-lab
    tags: |
      type=sha
      type=semver,pattern={{version}}
      type=raw,value=latest,enable={{is_default_branch}}
```

Прогон по тегу `v0.1.0` зелёный.

![Список тегов пакета в GHCR](screenshots/lesson2-task02-ghcr-tags.png)

```text
$ docker pull localhost:8081/docker/aydaraliev/pipeline-lab:0.1.0
Digest: sha256:f8998c6e2a64668045df921abc4619c4953f1176e41a9e548f6c67b4f854e93b
$ curl http://localhost:8080
{"service":"demo-app","version":"0.1.0"}
```

---

### Задание 3 (`task03-trivyignore`). HIGH-находки и осознанный `.trivyignore`
- **Шаг 1 (`severity: CRITICAL,HIGH`, `ignore-unfixed: false`):** прогон упал с `Total: 51 (HIGH: 51, CRITICAL: 0)`.
- **Ответ на вопрос из шага 1:** у всех 51 находок в колонке `Status` стоит `affected`, `fix_deferred` или `will_not_fix`, а `Fixed Version` пустая. Значит, в Debian 13 (`trixie`) для этих пакетов (`util-linux`, `ncurses`, `perl-base`, `libudev1` и др.) исправления ещё нет. Починить все находки сейчас нельзя, потому что обновлять просто нечем. Можно сменить дистрибутив (например, на Alpine или distroless), но это отдельная работа с проверкой совместимости.
- **Шаг 2 (`ignore-unfixed: true`):** прогон зелёный. Находок без исправления Trivy больше не считает, и уязвимостей `CRITICAL`/`HIGH` с доступным фиксом осталось 0.
- **Шаг 3 (`.trivyignore`):** добавил в корень [`.trivyignore`](.trivyignore) с комментарием, почему там пусто и когда файл пересматривать, и подключил его через `trivyignores: .trivyignore`. Прогон зелёный.

```text
# Базовый образ: python:3.12-slim (Debian 13 trixie).
# Trivy с severity CRITICAL,HIGH и ignore-unfixed: true не находит уязвимостей с исправлением.
# В первом прогоне было 51 HIGH, у всех нет фикса в Debian (affected / fix_deferred / will_not_fix),
# например util-linux, ncurses, perl-base, libudev1. Починить их сейчас нельзя, поэтому
# ignore-unfixed их пропускает, а в этот файл они не вносятся.
#
# Сюда добавляем CVE только если решили её не чинить, и обязательно пишем причину.
# Файл пересматриваем, когда обновляем базовый образ.
#
# Пример:
# CVE-YYYY-NNNNN  # пакет не используется в рантайме, пересмотреть при обновлении образа
```

---

### Задание 4 (`task04-broken-pipeline`). Починка сломанного пайплайна
Скопировал `templates/ci-broken.yml` в `.github/workflows/broken.yml` и исправлял ошибки по одной:

1. **Ошибка 1:** лишний отступ в 2 пробела у `- run: ruff check app`. YAML невалидный, джобы не запустились. Выровнял шаг по остальным.
2. **Ошибка 2:** `repository name must be lowercase` из-за `IMAGE: ghcr.io/${{ github.repository_owner }}/DEMO-APP`. Заменил на `IMAGE: ghcr.io/${{ github.repository }}`.
3. **Ошибка 3:** `403 Forbidden` при `docker push`, потому что не было логина в GHCR. Добавил шаг `docker/login-action@v3` с `username: ${{ github.actor }}` и `password: ${{ secrets.GITHUB_TOKEN }}`.

После этого прогон `broken.yml` стал зелёным, и я удалил файл `.github/workflows/broken.yml` (`git rm`).

![Итоговый зелёный прогон broken.yml](screenshots/lesson2-task04-broken-fixed.png)

---

### Задание 5 (`task05-smoke-test`). Smoke-тест в пайплайне
Добавил джобу `smoke` (`needs: docker`). Она логинится в GHCR, скачивает опубликованный образ, запускает контейнер на `8000:8000`, опрашивает `/health` (без `|| true`) и проверяет, что в ответе `/` есть нужная версия:

```yaml
  smoke:
    needs: docker
    runs-on: ubuntu-latest
    steps:
      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Pull pushed image
        run: docker pull "${{ needs.docker.outputs.scan_tag }}"

      - name: Start container and verify /health and /
        run: |
          docker run -d --name smoke-app -p 8000:8000 "${{ needs.docker.outputs.scan_tag }}"
          trap 'docker logs smoke-app || true; docker rm -f smoke-app || true' EXIT
          for i in $(seq 1 15); do
            if curl -fsS http://localhost:8000/health >/tmp/health.json 2>/dev/null; then
              break
            fi
            sleep 1
          done
          curl -fsS http://localhost:8000/health
          curl -fsS http://localhost:8000/ | tee /tmp/index.json
          grep -F "${{ needs.docker.outputs.app_version }}" /tmp/index.json
```

- **Красный прогон:** временно сделал так, чтобы `/health` отвечал `500`. `lint-test` и `docker` зелёные, `smoke` упал с `curl: (22) The requested URL returned error: 500` (`exit code 22`).
- **Зелёный прогон:** вернул `/health`, все три джобы (`lint-test`, `docker`, `smoke`) зелёные.

![Красный прогон smoke со сломанным /health](screenshots/lesson2-task05-smoke-red.png)

![Финальный зелёный прогон smoke](screenshots/lesson2-task05-smoke-green.png)

---

### Задание 6 (`task06-promotion`). Promotion: `staging` → `release`
В JCR создал два локальных Docker-репозитория: `docker-staging-local` и `docker-release-local`.

![Репозитории docker-staging-local и docker-release-local в JCR](screenshots/lesson2-task06-jcr-repos.png)

```text
$ jf rt docker-promote pipeline-lab docker-staging-local docker-release-local --source-tag=1.0.0 --copy=true
17:57:14 [Info] Promoted image pipeline-lab to: docker-release-local repository.

$ jf rt s "docker-release-local/"
17:57:14 [Info] Searching artifacts...
17:57:14 [Info] Found 14 artifacts.
```

Ключевые файлы в `docker-release-local`: `docker-release-local/pipeline-lab/1.0.0/list.manifest.json` (`sha256: fce3335a41fec397d73ea676c9b1593f6773b86277589dfca817dd97e6b319fd`), слои и манифест аттестации.

Обновлённый `docker-compose.deploy.yml`:
```yaml
name: demo-app

services:
  app:
    image: localhost:8081/docker-release-local/pipeline-lab:1.0.0
    container_name: demo-app
    ports:
      - "8080:8000"
    restart: unless-stopped
```

**Ответ на вопрос (чем promotion отличается от прямого `docker push` в release):**
При promotion в `release` попадает тот же образ с тем же digest, который уже прошёл CI, Trivy, smoke-тест и проверку в `staging`. Всё происходит на стороне сервера, без пересборки и без повторной загрузки слоёв. Так видно, откуда образ взялся, а образы в staging и в release точно одинаковые. Ещё можно дать право писать в `release` только процессу промоушена.

---

### Задание 7 (`task07-rollback`). Откат на предыдущую версию
Выпустил релиз `v1.0.1`, провёл его через `docker-staging-local` → `docker-release-local` и задеплоил. Потом откатился обратно на `1.0.0` без изменения кода и без пересборки:

```bash
sed -i 's|:1.0.1|:1.0.0|' docker-compose.deploy.yml
time docker compose -f docker-compose.deploy.yml up -d
```

```text
BEFORE ROLLBACK (1.0.1):
{"service":"demo-app","version":"1.0.1"}

ROLLBACK TIME:
real    0m10.357s

AFTER ROLLBACK (1.0.0):
{"service":"demo-app","version":"1.0.0"}
{"status":"ok"}
```

**Ответы на вопросы:**
1. **Сколько занял откат:** 10.4 с. Полный выпуск новой версии занимает около 2 минут (CI 1 м 10 с плюс pull, push, promote и deploy), то есть откат примерно в 12 раз быстрее.
2. **Что было бы без реестра (сборка на сервере при деплое):** пришлось бы собирать образ заново. Зависимости или системные пакеты могли бы оказаться другими, всё зависело бы от внешних зеркал, и откат занял бы минуты, а не секунды.
3. **Почему `latest` не подходит для отката:** тег `latest` меняется. После деплоя новой версии он уже указывает на сломанный образ, и старый по нему не вернуть. Теги `sha-...` и семвер (`1.0.0`) всегда указывают на один и тот же образ.

---

### Задание 8 (`task08-full-cycle`). Полный цикл и чек-лист самопроверки
- [x] В репозитории нет сломанных/лишних workflow (`broken.yml` удалён): ![workflows](screenshots/lesson2-task08-check1-workflows.png)
- [x] `.trivyignore` с осмысленным комментарием: ![trivyignore](screenshots/lesson2-task08-check2-trivyignore.png)
- [x] Пайплайн зелёный по тегу (`v1.0.0`) и по ветке `main`: ![tag green](screenshots/lesson2-task08-check3-tag-green.png)
- [x] Deploy-файл смотрит в `docker-release-local` (в репозитории лежат `1.0.0` и `1.0.1`): ![release repo](screenshots/lesson2-task08-check4-release-repo.png)
- [x] Зелёные прогоны в Actions и откат к `1.0.0` за 10.4 с (меньше минуты): ![actions](screenshots/lesson2-task08-check5-actions.png)
