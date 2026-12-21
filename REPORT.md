# Отчёт по ДЗ_3_Модуль_2: Сквозной CI/CD-пайплайн (`pipeline-lab`)

**Репозиторий:** https://github.com/aydaraliev/pipeline-lab  
**GHCR-пакет (public):** https://github.com/aydaraliev/pipeline-lab/pkgs/container/pipeline-lab  
**Цепочка:** `git push` -> GitHub Actions (`lint-test` -> `docker` [Buildx GHA cache + Trivy + GHCR push] -> `smoke`) -> JFrog Container Registry (`docker-ghcr` -> `docker` -> `docker-staging-local` -> `docker-release-local`) -> `docker compose -f docker-compose.deploy.yml up -d`

**Про историю:** перед сдачей сжал историю в один коммит (`48ef819`) и почистил старые прогоны в Actions. Поэтому промежуточных коммитов (например, `1e700c25` из шага 7 занятия 1), прогонов занятия 1, `broken.yml` и тегов `v0.1.0` / `v1.0.1` в репозитории уже нет. Остались скриншоты и сами образы в GHCR и JCR (`0.1.0`, `1.0.0`, `1.0.1`, `sha-...`).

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

### Шаг 3-4. Сборка Docker-образа и сканирование Trivy (`CRITICAL`)
- До исправления: в базовом образе `python:3.8-slim` нашлись CRITICAL CVE (`openssl`, `perl-base`, `zlib1g` / `CVE-2023-45853`), Trivy завершился с `exit code 1`.
- После исправления: обновил базовый образ до `python:3.12-slim`, прогон зелёный.

![Упавший прогон Trivy](screenshots/lesson1-step4-trivy-fail.png)

![Зелёный прогон после обновления базового образа](screenshots/lesson1-step4-trivy-fixed.png)

### Шаг 5. Публикация в GHCR
Пакет `pipeline-lab` опубликован с тегами `<sha>` и `latest`, видимость поменял на `public`.

![Страница пакета pipeline-lab в GHCR](screenshots/lesson1-step5-ghcr.png)

### Шаг 6-7. JCR перед деплоем и локальный запуск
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

## Занятие 2. Задания task01-task08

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

Смотреть лучше на шаг `Build image`: 18 с с холодным кэшем и 6 с с тёплым. Общее время джобы `docker` прыгает, потому что большую часть съедают скачивание базы Trivy, логин и пуш. Строку "без кэша" записал до включения кэша, скриншота к ней нет. Первый прогон с кэшем вышел медленнее неё: `mode=max` ещё и выгружает все слои в кэш.

**Почему второй прогон быстрее:** слои образа и пакеты `pip` берутся из кэша GitHub Actions (`type=gha`). Неизменённые слои не пересобираются, зависимости заново не скачиваются.

**Почему пуш через `docker/build-push-action@v6` с `push: true`:** логин в GHCR делает отдельный шаг `docker/login-action@v3`. `build-push-action` сразу пушит все теги из `metadata-action`, без ручных `docker tag` / `docker push`, а слои берёт из GHA-кэша, так что пересборка занимает секунды. Шаг стоит после Trivy: если сканер упал, до пуша не доходит.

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
- **Шаг 2 (`ignore-unfixed: true`):** прогон зелёный. Находки без фикса Trivy пропускает, а с фиксом не осталось ни одной, так что выписывать CVE нечего: в свежем `python:3.12-slim` (Debian 13.8) все вышедшие исправления уже есть. Перепроверил тот же образ локально (`aquasec/trivy:0.77.0`):

```text
$ trivy image --severity CRITICAL,HIGH ghcr.io/aydaraliev/pipeline-lab:sha-48ef819
ghcr.io/aydaraliev/pipeline-lab:sha-48ef819 (debian 13.8)
Total: 51 (HIGH: 51, CRITICAL: 0)

$ trivy image --severity CRITICAL,HIGH --ignore-unfixed ghcr.io/aydaraliev/pipeline-lab:sha-48ef819
Target                                                     Type        Vulnerabilities
ghcr.io/aydaraliev/pipeline-lab:sha-48ef819 (debian 13.8)  debian      0
.../blinker, click, flask, itsdangerous, jinja2,
    markupsafe, pip, werkzeug (METADATA)                   python-pkg  0
```

- **Шаг 3:** раз чинить нечего, оставил пустой `.trivyignore` с комментарием (путь 2). Если бы находка с фиксом была, я бы её чинил: это одна строка `apt-get install --only-upgrade <пакет>` в Dockerfile, и уязвимость действительно закрыта. Минус в том, что образ расходится с базовым и эту строку потом надо не забыть убрать. Подавлять через `.trivyignore` имеет смысл, когда фикса нет или пакет не используется в рантайме, но тогда файл надо пересматривать при каждом обновлении базового образа.
- **`.trivyignore`:** лежит в корне ([`.trivyignore`](.trivyignore)), подключён через `trivyignores: .trivyignore`, прогон зелёный.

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
Добавил джобу `smoke` (`needs: docker`). Она логинится в GHCR, скачивает опубликованный образ по тегу `sha-<hash>`, запускает контейнер на `8000:8000`, опрашивает `/health` (без `|| true`) и проверяет, что в ответе `/` есть нужная версия:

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

`scan_tag` теперь выбирается явно по префиксу `sha-`. Раньше там было `.tags[0]`, но `metadata-action` сортирует теги по приоритету (semver, `latest`, `sha`), и на `main` первым оказывался `latest`. Smoke тогда мог проверить не тот образ:

```yaml
- name: Expose scan tag
  id: tag
  run: |
    echo "scan_tag=$(jq -r '.tags[] | select(contains(":sha-"))' <<< '${{ steps.meta.outputs.json }}')" >> "$GITHUB_OUTPUT"
```

- **Красный прогон:** временно сделал так, чтобы `/health` отвечал `500`. `lint-test` и `docker` зелёные, `smoke` упал с `curl: (22) The requested URL returned error: 500` (`exit code 22`).
- **Зелёный прогон:** вернул `/health`, все три джобы (`lint-test`, `docker`, `smoke`) зелёные.

![Красный прогон smoke со сломанным /health](screenshots/lesson2-task05-smoke-red.png)

![Финальный зелёный прогон smoke](screenshots/lesson2-task05-smoke-green.png)

---

### Задание 6 (`task06-promotion`). Promotion: `staging` -> `release`
В JCR создал два локальных Docker-репозитория: `docker-staging-local` и `docker-release-local`.

![Репозитории docker-staging-local и docker-release-local в JCR](screenshots/lesson2-task06-jcr-repos.png)

```text
$ jf rt docker-promote pipeline-lab docker-staging-local docker-release-local --source-tag=1.0.0 --copy=true
17:57:14 [Info] Promoted image pipeline-lab to: docker-release-local repository.

$ jf rt s "docker-release-local/"
17:57:14 [Info] Searching artifacts...
17:57:14 [Info] Found 14 artifacts.
```

Ключевой файл: `docker-release-local/pipeline-lab/1.0.0/list.manifest.json` (`sha256: fce3335a41fec397d73ea676c9b1593f6773b86277589dfca817dd97e6b319fd`), остальное: манифесты платформ, слои и манифест аттестации.

Список файлов в release-репозитории. Снимал позже, когда туда уже приехал `1.0.1` из задания 7, поэтому файлов 29, а не 14:

```text
$ jf rt s "docker-release-local/" | jq -r '.[].path' | sort
docker-release-local/.jfrog/pipeline-lab/v1/referrers.json
docker-release-local/pipeline-lab/1.0.0/list.manifest.json
docker-release-local/pipeline-lab/1.0.1/list.manifest.json
docker-release-local/pipeline-lab/sha256:2de182b07435c99b1edf976b42b0fb8b2610eecb167145ccd4ae9f8f3f0acfc7/manifest.json
docker-release-local/pipeline-lab/sha256:2de182b07435c99b1edf976b42b0fb8b2610eecb167145ccd4ae9f8f3f0acfc7/sha256__44136fa355b3678a1146ad16f7e8649e94fb4fc21fe77e8310c060f61caaff8a
docker-release-local/pipeline-lab/sha256:2de182b07435c99b1edf976b42b0fb8b2610eecb167145ccd4ae9f8f3f0acfc7/sha256__c2d3044a28b7b42d4c8ae3bdf69f822d0dfe0791624783c65deaa611a1aeb77a
docker-release-local/pipeline-lab/sha256:c382be4a1f8364bd90219c20f2bef87f7435595b9ed5646ac3f628dc454ff7a8/manifest.json
docker-release-local/pipeline-lab/sha256:c382be4a1f8364bd90219c20f2bef87f7435595b9ed5646ac3f628dc454ff7a8/sha256__00bfd61f23e6dc859d54b11457108667a7c8e9714bb6d694d7b09b95d9da4964
docker-release-local/pipeline-lab/sha256:c382be4a1f8364bd90219c20f2bef87f7435595b9ed5646ac3f628dc454ff7a8/sha256__0cd64702832a5ff5558d5ef466e1afe10ad9b520c9b93604a0ce03c1c6d5a026
docker-release-local/pipeline-lab/sha256:c382be4a1f8364bd90219c20f2bef87f7435595b9ed5646ac3f628dc454ff7a8/sha256__19d6989905c1b36457d31cfb5af7a3ca8710204f25b922e623b660286088d8e9
docker-release-local/pipeline-lab/sha256:c382be4a1f8364bd90219c20f2bef87f7435595b9ed5646ac3f628dc454ff7a8/sha256__7e491ac8ab84d7386bdafa69ec97ad3503f4e0f958386f3b4174afb4d3ed9158
docker-release-local/pipeline-lab/sha256:c382be4a1f8364bd90219c20f2bef87f7435595b9ed5646ac3f628dc454ff7a8/sha256__95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b
docker-release-local/pipeline-lab/sha256:c382be4a1f8364bd90219c20f2bef87f7435595b9ed5646ac3f628dc454ff7a8/sha256__a60f705b6f2be224b2b7e953f0ca53465e9738ff1e549a65b77864c3252bdfcd
docker-release-local/pipeline-lab/sha256:c382be4a1f8364bd90219c20f2bef87f7435595b9ed5646ac3f628dc454ff7a8/sha256__bfa8fec01d60d3a81655ba3304df557ff4773d20e0345761d52cbac4054c166d
docker-release-local/pipeline-lab/sha256:c382be4a1f8364bd90219c20f2bef87f7435595b9ed5646ac3f628dc454ff7a8/sha256__df92cacc293f84791bc2735ed86c57a9008a2cd1d4b01683f46db03ebcb35bbc
docker-release-local/pipeline-lab/sha256:c382be4a1f8364bd90219c20f2bef87f7435595b9ed5646ac3f628dc454ff7a8/sha256__e5e373e64bff7eed8da72c80b5fd19e748980780c24da11386791d3cf925d02a
docker-release-local/pipeline-lab/sha256:d0ca7ebd81a049ebd797d20f53f664015a08bd388012aa994315a207b03cd2ca/manifest.json
docker-release-local/pipeline-lab/sha256:d0ca7ebd81a049ebd797d20f53f664015a08bd388012aa994315a207b03cd2ca/sha256__00bfd61f23e6dc859d54b11457108667a7c8e9714bb6d694d7b09b95d9da4964
docker-release-local/pipeline-lab/sha256:d0ca7ebd81a049ebd797d20f53f664015a08bd388012aa994315a207b03cd2ca/sha256__0cd64702832a5ff5558d5ef466e1afe10ad9b520c9b93604a0ce03c1c6d5a026
docker-release-local/pipeline-lab/sha256:d0ca7ebd81a049ebd797d20f53f664015a08bd388012aa994315a207b03cd2ca/sha256__19d6989905c1b36457d31cfb5af7a3ca8710204f25b922e623b660286088d8e9
docker-release-local/pipeline-lab/sha256:d0ca7ebd81a049ebd797d20f53f664015a08bd388012aa994315a207b03cd2ca/sha256__7e491ac8ab84d7386bdafa69ec97ad3503f4e0f958386f3b4174afb4d3ed9158
docker-release-local/pipeline-lab/sha256:d0ca7ebd81a049ebd797d20f53f664015a08bd388012aa994315a207b03cd2ca/sha256__95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b
docker-release-local/pipeline-lab/sha256:d0ca7ebd81a049ebd797d20f53f664015a08bd388012aa994315a207b03cd2ca/sha256__a60f705b6f2be224b2b7e953f0ca53465e9738ff1e549a65b77864c3252bdfcd
docker-release-local/pipeline-lab/sha256:d0ca7ebd81a049ebd797d20f53f664015a08bd388012aa994315a207b03cd2ca/sha256__df92cacc293f84791bc2735ed86c57a9008a2cd1d4b01683f46db03ebcb35bbc
docker-release-local/pipeline-lab/sha256:d0ca7ebd81a049ebd797d20f53f664015a08bd388012aa994315a207b03cd2ca/sha256__e5e373e64bff7eed8da72c80b5fd19e748980780c24da11386791d3cf925d02a
docker-release-local/pipeline-lab/sha256:d0ca7ebd81a049ebd797d20f53f664015a08bd388012aa994315a207b03cd2ca/sha256__eb5951a770338b39ff56abeab8b50f19c2895d001ede69f51c4019db1b23afd3
docker-release-local/pipeline-lab/sha256:e8542990f4d03ea1deb2633206c5dffb18a36cbf6f6114a85208002fbb718d10/manifest.json
docker-release-local/pipeline-lab/sha256:e8542990f4d03ea1deb2633206c5dffb18a36cbf6f6114a85208002fbb718d10/sha256__10aaf4e948635f67fe38e057ec4d96986e9a2242f229dc48ef4456aa3596d5ae
docker-release-local/pipeline-lab/sha256:e8542990f4d03ea1deb2633206c5dffb18a36cbf6f6114a85208002fbb718d10/sha256__44136fa355b3678a1146ad16f7e8649e94fb4fc21fe77e8310c060f61caaff8a
```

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
Выпустил `v1.0.1`, перенёс его из `docker-staging-local` в `docker-release-local` той же командой `jf rt docker-promote` (`--source-tag=1.0.1`) и задеплоил. В списке файлов из задания 6 он виден как `pipeline-lab/1.0.1/list.manifest.json`. Потом откатился на `1.0.0`, ничего не меняя в коде и не пересобирая:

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
3. **Почему `latest` не подходит для отката:** `latest` переезжает на каждую новую версию, после деплоя он указывает уже на сломанный образ. Теги `sha-...` и `1.0.0` никто не перезаписывает, поэтому по ним всегда можно вернуться. Но это договорённость, а не гарантия: у меня `1.0.0` в GHCR перезаписался при повторном прогоне тега. Железно неизменяем только digest, поэтому для надёжности деплоят по digest или запрещают перезапись тегов в release-репозитории.

---

### Задание 8 (`task08-full-cycle`). Полный цикл и чек-лист самопроверки
- [x] В репозитории нет сломанных/лишних workflow (`broken.yml` удалён): ![workflows](screenshots/lesson2-task08-check1-workflows.png)
- [x] `.trivyignore` с осмысленным комментарием: ![trivyignore](screenshots/lesson2-task08-check2-trivyignore.png)
- [x] Пайплайн зелёный по тегу (`v1.0.0`) и по ветке `main`: ![tag green](screenshots/lesson2-task08-check3-tag-green.png)
- [x] Deploy-файл смотрит в `docker-release-local` (скриншот сделан сразу после promotion `1.0.0`, `1.0.1` попал туда позже, он есть в списке файлов в задании 6): ![release repo](screenshots/lesson2-task08-check4-release-repo.png)
- [x] Зелёные прогоны в Actions: ![actions](screenshots/lesson2-task08-check5-actions.png)
- [x] Откат к `1.0.0` занял 10.4 с, вывод в задании 7.
