# Переезд прода alyans-em.ru на prod-bg1

Для автора. **Выполнен 2026-12-04** (`log/2026-12-04-pereezd-proda-prod-bg1.md`); срок был — до 2026-12-08. Все шаги делает автор; Claude Code доступа к серверам не имеет.

Сервер prod-bg1 — 45.90.33.71 (Beget, Санкт-Петербург; 6 ядер / 12 ГБ / 150 ГБ). **Ubuntu 26.04.1 LTS, ядро 7.0 — не 24.04; `sudo` здесь — sudo-rs.** Вход: `ssh -i $env:USERPROFILE\.ssh\beget_prod serega@45.90.33.71`, `sudo` с паролем. Ниже «прежняя машина» — та, с которой переезжает прод; 2026-12-04 это был prod-ru1, 137.22.148.13 (`docs/runbooks/prod-ru1.md`), снят в тот же день. Прежняя машина работает до шага 15.

Что получится — та же схема, что была на prod-ru1: таймер `alyans-release` раз в 2 минуты смотрит ветку `prod` в GitHub; новый коммит собирается в чистом каталоге на Node 22 из `/opt/node22`, кладётся в `/var/www/alyans/prod/releases/` под своим хешем, ссылка `current` переключается атомарно и проверяется по `https://alyans-em.ru/version.txt`. Nginx раздаёт `/var/www/alyans/prod/current`.

**Сертификат до DNS — временный самоподписанный.** Vhost ссылается на нейтральный путь `/etc/ssl/alyans-em.ru/{fullchain,privkey}.pem`. До смены DNS там лежит самоподписанный сертификат на 7 дней (шаг 9) — только чтобы vhost прошёл `nginx -t`; сайт на prod-bg1 проверяется по https с `curl -k`. Сразу после смены DNS certbot выпускает сертификат Let's Encrypt через webroot (шаг 12), и файлы заменяются симлинками на `/etc/letsencrypt/live/alyans-em.ru/`. Сам vhost при этом не правится; продление идёт через webroot. Между шагами 11 и 12 https у посетителей отдаёт ошибку сертификата — простой принят автором как цена отказа от передачи закрытого ключа через ПК (`DECISIONS.md`, 2026-12-04). Для нулевого простоя есть второй вариант шага 9 — перенос сертификата с прежней машины.

Что уже стоит на машине (от Ревизора Пульта): ufw — входящие 22/80/443; fail2ban; unattended-upgrades; nginx со стоком `00-default-drop`; certbot; Docker. Исходящие проверены: `github.com:22`, `api.telegram.org:443`, `smtp.yandex.ru:465`; `nodejs.org` — проверка шага 1.

**Соседи — не трогать:** сайт `watch.serega-hub.ru` (nginx) и контейнер Gatus `pult-observer` на `127.0.0.1:8080`. Позже на машину приедет прод Notafil: наши vhost и пользователь — только свои, без `default_server`. Nginx общий — только `nginx -t` и `reload`, никогда `restart`; чужие vhost не правятся.

Правила на весь runbook:
- результат шага не совпал с «Ожидается» — стоп, следующий шаг не выполняется, сначала откат шага;
- все команды на prod-bg1 — из каталога `/`;
- после каждого `reload` nginx — `sleep 2` и **сверка соседей** (шаг 1) с эталоном шага 1;
- журналы — `sudo journalctl`: без `sudo` журнал пуст;
- `alyans-deploy` не входит ни в `sudo`, ни в `docker`, ни в `adm`: группа `docker` равна root.

**sudo-rs.** В runbook-е — только формы, которые sudo-rs поддерживает по своей документации: `sudo команда`, `sudo -u пользователь команда`, `sudo -v`, `sudo -u пользователь env -i HOME=… PATH=… команда`, `sudo` справа от `|` (`… | sudo tee`, `… | sudo install … /dev/stdin`). Флаг `-H` не используется: sudo-rs принимает его только для совместимости и игнорирует — `HOME` целевого пользователя ставится всегда. `sudo -v` перед конвейерами — чтобы пароль спросили до них, а не посреди конвейера. Все эти формы пробуются в шаге 1.

Единственный плейсхолдер на весь файл — `<хеш>` в шагах 7 и 10: полный хеш коммита в `main`, в котором лежат и `deploy/`, и `deploy/nginx/alyans-em.ru.bg1.conf`; его называет отчёт Claude Code. 2026-12-04 это был `4d8903f31827655aab6e49e694b007d4a6420621`.

---

## Шаг 1. Разведка — только чтение

**Где:** prod-bg1, автор под `serega`.

```
cd /
sudo -v
ls -l /etc/nginx/sites-enabled/
sudo nginx -T 2>/dev/null | grep -E 'server_name|listen'
sudo ss -tlnp | grep nginx
id alyans-deploy
ls /opt
ls -la /var/www
git --version
command -v adduser deluser
ls -l /etc/letsencrypt/options-ssl-nginx.conf
curl -sSI https://nodejs.org/dist/ | head -1
```

**Сверка соседей** — эти же четыре строки повторяются после каждого `reload` nginx:
```
curl -sS -o /dev/null -w '%{http_code}\n' https://watch.serega-hub.ru/
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8080/
curl -sS -H 'Host: nope.invalid' http://127.0.0.1/
curl -sS --resolve nope.invalid:443:127.0.0.1 https://nope.invalid/
```

**Пробы sudo-rs** — каждая форма, которая дальше встречается в runbook-е, на безвредной команде; после каждой строки — код выхода:
```
sudo --version
sudo true; echo $?
sudo -u nobody true; echo $?
sudo -u nobody env -i HOME=/nonexistent PATH=/usr/bin:/bin true; echo $?
echo probe | sudo -u nobody tee /dev/null; echo $?
echo probe | sudo tee /dev/null; echo $?
echo probe | sudo install -o root -g root -m 600 /dev/stdin /root/sudo-rs-probe; echo $?
sudo cat /root/sudo-rs-probe
sudo rm /root/sudo-rs-probe; echo $?
sudo -u nobody sh -c 'echo "$HOME"'
sudo env | grep '^PATH='
```

**Ожидается — эталон «до», записать фактом:**
- `watch.serega-hub.ru` — `401`;
- `127.0.0.1:8080` — `200`;
- `nope.invalid` на 80 — `curl: (52) Empty reply from server`;
- `nope.invalid` на 443 — `curl: (35) …` (отказ рукопожатия);
- в `nginx -T` нет `server_name alyans-em.ru` и `www.alyans-em.ru`; `default_server` — только в `00-default-drop`;
- `ss` — записать, слушает ли nginx `[::]:80` и `[::]:443` (для сведения; наш vhost — только IPv4, AAAA-записи у домена нет);
- `id alyans-deploy` — `no such user`;
- в `/opt` нет `node22` и `node-v22.*`; в `/var/www` нет `alyans` и `letsencrypt`;
- `git --version` печатает версию;
- `command -v adduser deluser` — оба пути;
- `options-ssl-nginx.conf` — записать, есть ли (для сведения: vhost его не подключает — `ssl_protocols TLSv1.2 TLSv1.3` и `ssl_prefer_server_ciphers off` вписаны в сам vhost, он работает при любом ответе);
- `nodejs.org` — `HTTP/2 200` (или `HTTP/1.1 200`);
- пробы sudo-rs: `sudo --version` — `sudo-rs …`; все коды — `0`; `sudo cat` печатает `probe`; `HOME` у `nobody` — его домашний каталог из `/etc/passwd`, не `/home/serega`; `PATH` под `sudo` содержит `/usr/sbin` и `/usr/bin`.

Иначе — стоп, ничего не менять, вывод Ревизору. **Если `nodejs.org` не отвечает `200` — стоп, Ревизору:** без него шаг 6 невозможен. Если не прошла какая-то проба sudo-rs — стоп, Ревизору: runbook на этой форме не выполнять.

**Откат:** не нужен; проба `install` убирает свой файл сама.

---

## Шаг 2. Пользователь alyans-deploy и каталоги

**Где:** prod-bg1.

```
cd /
sudo adduser --system --group --home /var/lib/alyans-deploy --shell /usr/sbin/nologin alyans-deploy
sudo install -d -o alyans-deploy -g alyans-deploy -m 700 /var/lib/alyans-deploy/.ssh /var/lib/alyans-deploy/state
sudo install -d -o root -g root -m 755 /var/www/alyans
sudo install -d -o alyans-deploy -g www-data -m 2750 /var/www/alyans/prod /var/www/alyans/prod/releases
sudo ls -la /var/lib/alyans-deploy /var/www/alyans /var/www/alyans/prod
id alyans-deploy
id -nG alyans-deploy | tr ' ' '\n' | grep -xE 'sudo|docker|adm' || echo "чужих групп нет"
```

**Ожидается:**
- `.ssh` и `state` — `drwx------ alyans-deploy alyans-deploy`;
- `/var/www/alyans` — `drwxr-xr-x root root`;
- `prod` и `prod/releases` — `drwxr-s--- alyans-deploy www-data`;
- `id alyans-deploy` — только группа `alyans-deploy`;
- последняя строка — `чужих групп нет`. **Если напечатано `sudo`, `docker` или `adm` — стоп и откат шага:** группа `docker` равна root.

**Откат:**
```
sudo rm -r /var/www/alyans
sudo deluser --system alyans-deploy
sudo rm -r /var/lib/alyans-deploy
```

---

## Шаг 3. Ключ только для чтения

**Где:** prod-bg1, затем GitHub в браузере.

```
cd /
sudo -u alyans-deploy ssh-keygen -t ed25519 -N "" -C "alyans-site ro (prod-bg1 45.90.33.71)" -f /var/lib/alyans-deploy/.ssh/id_ed25519_alyans-site-ro
sudo cat /var/lib/alyans-deploy/.ssh/id_ed25519_alyans-site-ro.pub
sudo -u alyans-deploy ssh-keygen -lf /var/lib/alyans-deploy/.ssh/id_ed25519_alyans-site-ro.pub
```

Открытую половину — в `SeregaCh/alyans-site` → Settings → Deploy keys → Add deploy key. Заголовок: `alyans-site ro (prod-bg1 45.90.33.71)`. Галочку **«Allow write access» не ставить**. Ключ прежней машины пока не трогать — он снимается на шаге 15.

**Ожидается:** в Deploy keys новый ключ с пометкой `Read-only`; его отпечаток в GitHub совпадает с выводом `ssh-keygen -lf` — записать.

**Откат:** удалить новый ключ в Deploy keys; `sudo rm /var/lib/alyans-deploy/.ssh/id_ed25519_alyans-site-ro /var/lib/alyans-deploy/.ssh/id_ed25519_alyans-site-ro.pub`.

---

## Шаг 4. known_hosts из опубликованной строки GitHub

**Где:** prod-bg1. `ssh-keyscan` не используется: он берёт ключ у того, кто ответил, а не у GitHub.

```
cd /
sudo -v
echo 'github.com ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOMqqnkVzrm0SdG6UOoqKLsabgH5C9okWi0dh2l9GKJl' | sudo -u alyans-deploy tee /var/lib/alyans-deploy/.ssh/known_hosts >/dev/null
sudo chmod 600 /var/lib/alyans-deploy/.ssh/known_hosts
sudo -u alyans-deploy ssh-keygen -lf /var/lib/alyans-deploy/.ssh/known_hosts
```

**Ожидается:** `256 SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU github.com (ED25519)`.

**Откат:** `sudo rm /var/lib/alyans-deploy/.ssh/known_hosts`.

---

## Шаг 5. Клон ветки prod

**Где:** prod-bg1.

```
cd /
sudo -u alyans-deploy git -c core.sshCommand="ssh -i /var/lib/alyans-deploy/.ssh/id_ed25519_alyans-site-ro -o IdentitiesOnly=yes -o StrictHostKeyChecking=yes -o UserKnownHostsFile=/var/lib/alyans-deploy/.ssh/known_hosts" clone --branch prod git@github.com:SeregaCh/alyans-site.git /var/lib/alyans-deploy/src
sudo -u alyans-deploy git -C /var/lib/alyans-deploy/src config core.sshCommand "ssh -i /var/lib/alyans-deploy/.ssh/id_ed25519_alyans-site-ro -o IdentitiesOnly=yes -o StrictHostKeyChecking=yes -o UserKnownHostsFile=/var/lib/alyans-deploy/.ssh/known_hosts"
sudo -u alyans-deploy git -C /var/lib/alyans-deploy/src log -1 --format='%H %s' origin/prod
```

**Ожидается:** клон без вопроса о ключе хоста; последний коммит `origin/prod` — `8e142bb209f5896eb05bef2b32b8ec139be33af4`, пока открытый PR main → prod не слит (его сливают только на шаге 14). Этот хеш дальше называется «хеш prod».

**Откат:** `sudo rm -r /var/lib/alyans-deploy/src`.

---

## Шаг 6. Node 22.23.5 в /opt/node22

Версия — **22.23.5**, актуальный патч LTS 22.x на 2026-12-04 (`nodejs.org/dist/latest-v22.x/`, выпуск 2026-11-11). Node ставится отдельным каталогом и виден только службе `alyans-release` — через `Environment=PATH=/opt/node22/bin:…` в её юните. Системный Node не ставится.

**Где:** prod-bg1.

```
cd /tmp
curl -fsSLO https://nodejs.org/dist/v22.23.5/node-v22.23.5-linux-x64.tar.xz
curl -fsSLO https://nodejs.org/dist/v22.23.5/SHASUMS256.txt
grep ' node-v22.23.5-linux-x64.tar.xz$' SHASUMS256.txt | sha256sum -c -
sudo tar -xJf node-v22.23.5-linux-x64.tar.xz -C /opt
sudo chown -R root:root /opt/node-v22.23.5-linux-x64
sudo ln -sfn /opt/node-v22.23.5-linux-x64 /opt/node22
rm node-v22.23.5-linux-x64.tar.xz SHASUMS256.txt
cd /
sudo -u alyans-deploy env -i HOME=/var/lib/alyans-deploy PATH=/opt/node22/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin node -v
sudo -u alyans-deploy env -i HOME=/var/lib/alyans-deploy PATH=/opt/node22/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin npm -v
command -v node || echo "системного node нет"
```

**Ожидается:**
- `sha256sum -c` — `node-v22.23.5-linux-x64.tar.xz: OK`;
- от `alyans-deploy` с PATH службы — `v22.23.5`, `npm -v` печатает версию;
- последняя строка — `системного node нет`.

`package.json` требует Node `^22.19.0` — 22.23.5 подходит.

**Откат:**
```
sudo rm /opt/node22
sudo rm -r /opt/node-v22.23.5-linux-x64
```

---

## Шаг 7. Скрипты и юниты

**Где:** prod-bg1. Скрипты и юниты — из коммита `<хеш>`.

```
cd /
sudo -v
sudo -u alyans-deploy git -C /var/lib/alyans-deploy/src fetch origin main
sudo -u alyans-deploy git -C /var/lib/alyans-deploy/src merge-base --is-ancestor <хеш> origin/main && echo in-main
sudo install -d -o root -g root -m 755 /usr/local/lib/alyans-deploy
sudo -u alyans-deploy git -C /var/lib/alyans-deploy/src show <хеш>:deploy/release.sh | sudo install -o root -g root -m 755 /dev/stdin /usr/local/lib/alyans-deploy/release.sh
sudo -u alyans-deploy git -C /var/lib/alyans-deploy/src show <хеш>:deploy/rollback.sh | sudo install -o root -g root -m 755 /dev/stdin /usr/local/lib/alyans-deploy/rollback.sh
sudo -u alyans-deploy git -C /var/lib/alyans-deploy/src show <хеш>:deploy/alyans-release.service | sudo install -o root -g root -m 644 /dev/stdin /etc/systemd/system/alyans-release.service
sudo -u alyans-deploy git -C /var/lib/alyans-deploy/src show <хеш>:deploy/alyans-release.timer | sudo install -o root -g root -m 644 /dev/stdin /etc/systemd/system/alyans-release.timer
sudo systemctl daemon-reload
ls -l /usr/local/lib/alyans-deploy /etc/systemd/system/alyans-release.*
systemd-analyze verify /etc/systemd/system/alyans-release.service /etc/systemd/system/alyans-release.timer
systemctl show alyans-release.service -p Environment
systemctl list-timers --all | grep -i alyans || echo "таймер не включён"
```

**Ожидается:**
- `in-main`;
- два скрипта `-rwxr-xr-x root root`, два юнита `-rw-r--r-- root root`;
- `systemd-analyze verify` без ошибок;
- `Environment=PATH=/opt/node22/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`;
- последняя строка — `таймер не включён`. **Таймер на этом шаге не включается.**

**Откат:**
```
sudo rm -r /usr/local/lib/alyans-deploy
sudo rm /etc/systemd/system/alyans-release.service /etc/systemd/system/alyans-release.timer
sudo systemctl daemon-reload
```

---

## Шаг 8. Первый релиз вручную, с --no-verify

**Где:** prod-bg1, из каталога `/`. Запуск напрямую от `alyans-deploy`, не через service; PATH и HOME — как у службы (`env -i`): системного Node нет, без `/opt/node22/bin` скрипт не найдёт `npm`. Проверка по https здесь невозможна — vhost ещё нет. Поэтому `--no-verify`; скрипт принимает его только при пустом `releases/` и без `current`. Вывод на экране — журнал этого прогона.

```
cd /
sudo -u alyans-deploy env -i HOME=/var/lib/alyans-deploy PATH=/opt/node22/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin /usr/local/lib/alyans-deploy/release.sh --no-verify; echo "exit=$?"
sudo ls -l /var/www/alyans/prod /var/www/alyans/prod/releases
sudo cat /var/lib/alyans-deploy/state/current-sha
sudo cat /var/www/alyans/prod/current/version.txt
```

**Ожидается:**
- последняя строка вывода — `alyans-release: готово: ` и хеш prod из шага 5, `exit=0`;
- в `releases/` есть каталог с хешем prod, `current` указывает на него;
- `current-sha` и `version.txt` — тот же хеш.

**Откат:**
```
sudo rm /var/www/alyans/prod/current
sudo rm -r /var/www/alyans/prod/releases/8e142bb209f5896eb05bef2b32b8ec139be33af4
sudo rm -f /var/lib/alyans-deploy/state/current-sha /var/lib/alyans-deploy/state/failed-sha
```
(если хеш prod на шаге 5 был другим — в `rm -r` подставить его; `sudo ls /var/www/alyans/prod/releases` его покажет).

---

## Шаг 9. Временный самоподписанный сертификат

**Где:** prod-bg1. Сертификат нужен только затем, чтобы vhost с путями к сертификату прошёл `nginx -t` до DNS; посетители его не увидят как действующий — после шага 11 он сразу заменяется сертификатом Let's Encrypt (шаг 12). Ключ EC P-256, срок 7 дней: шаги 10–12 укладываются в него с запасом.

```
cd /
sudo install -d -o root -g root -m 755 /etc/ssl/alyans-em.ru
sudo openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -days 7 -subj "/CN=alyans-em.ru" -addext "subjectAltName=DNS:alyans-em.ru,DNS:www.alyans-em.ru" -keyout /etc/ssl/alyans-em.ru/privkey.pem -out /etc/ssl/alyans-em.ru/fullchain.pem
sudo chmod 600 /etc/ssl/alyans-em.ru/privkey.pem
sudo chmod 644 /etc/ssl/alyans-em.ru/fullchain.pem
sudo ls -l /etc/ssl/alyans-em.ru
sudo openssl x509 -in /etc/ssl/alyans-em.ru/fullchain.pem -noout -subject -enddate
sudo openssl x509 -in /etc/ssl/alyans-em.ru/fullchain.pem -noout -ext subjectAltName | grep -xF '    DNS:alyans-em.ru, DNS:www.alyans-em.ru'
```

**Ожидается:**
- в `/etc/ssl/alyans-em.ru`: `fullchain.pem` — `-rw-r--r-- root root`, `privkey.pem` — `-rw------- root root`;
- `subject` — `CN = alyans-em.ru`; `notAfter` — через 7 дней;
- `grep` печатает строку SAN ровно в таком виде — имена не искажены (опечатка в `-addext` даст другой SAN или пустой вывод).

**Откат:**
```
sudo rm -r /etc/ssl/alyans-em.ru
```

**Второй вариант — перенос действующего сертификата с прежней машины, для нулевого простоя https.** Закрытый ключ при этом проходит через ПК автора — поэтому 2026-12-04 вариант не выбран (`DECISIONS.md`). Кратко: на прежней машине `sudo install -o serega -g serega -m 600` файлов `fullchain.pem` и `privkey.pem` из `/etc/letsencrypt/live/alyans-em.ru/` в `~`; на ПК — `scp` с прежней машины, `scp` на prod-bg1, `Remove-Item`; на prod-bg1 — `sudo install -o root -g root` в `/etc/ssl/alyans-em.ru/` (`fullchain.pem` — `-m 644`, `privkey.pem` — `-m 600`), сверка ключа с сертификатом по открытому ключу:
```
sudo openssl x509 -in /etc/ssl/alyans-em.ru/fullchain.pem -noout -pubkey | openssl sha256
sudo openssl pkey -in /etc/ssl/alyans-em.ru/privkey.pem -pubout | openssl sha256
```
— две строки совпадают (сравнивается открытый ключ целиком: у ECDSA нет модуля); копии в `~` удаляются на всех трёх машинах. С этим вариантом в шагах 10 и 12 `curl -k` не нужен, а по SNI до шага 12 отдаётся перенесённый сертификат.

---

## Шаг 10. Nginx: vhost alyans-em.ru

**Где:** prod-bg1. Vhost — из коммита `<хеш>`: 80 для обоих имён (`/.well-known/acme-challenge/` из `/var/www/letsencrypt`, остальное — 301 на `https://alyans-em.ru`), 443 для `alyans-em.ru` (сайт) и для `www.alyans-em.ru` (301). Без `default_server`, без `X-Robots-Tag`.

```
cd /
sudo install -d -o root -g root -m 755 /var/www/letsencrypt
sudo curl -fsSL https://raw.githubusercontent.com/SeregaCh/alyans-site/<хеш>/deploy/nginx/alyans-em.ru.bg1.conf -o /etc/nginx/sites-available/alyans-em.ru
sudo grep -c 'default_server' /etc/nginx/sites-available/alyans-em.ru
sudo grep -c 'server_name' /etc/nginx/sites-available/alyans-em.ru
```
**Ожидается:** `0` и `3`. Иначе — стоп, `sudo rm /etc/nginx/sites-available/alyans-em.ru`.

Включение:
```
sudo ln -s /etc/nginx/sites-available/alyans-em.ru /etc/nginx/sites-enabled/alyans-em.ru
sudo nginx -t && sudo systemctl reload nginx
sleep 2
```

Проверки — до DNS, по `--resolve` на `127.0.0.1`. Пока сертификат самоподписанный (шаг 9), https проверяется с `curl -k`: проверяется ответ сайта, не доверие к сертификату.
```
curl -kfsS --resolve alyans-em.ru:443:127.0.0.1 https://alyans-em.ru/version.txt
sudo cat /var/lib/alyans-deploy/state/current-sha
curl -ksS -o /dev/null -w '%{http_code}\n' --resolve alyans-em.ru:443:127.0.0.1 https://alyans-em.ru/
curl -ksS -o /dev/null -w '%{http_code} %{redirect_url}\n' --resolve www.alyans-em.ru:443:127.0.0.1 https://www.alyans-em.ru/
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' --resolve alyans-em.ru:80:127.0.0.1 http://alyans-em.ru/
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' --resolve www.alyans-em.ru:80:127.0.0.1 http://www.alyans-em.ru/
curl -ksS -o /dev/null -w '%{http_code}\n' --resolve alyans-em.ru:443:127.0.0.1 https://alyans-em.ru/net-takoy-stranitsy/
curl -kfsS --resolve alyans-em.ru:443:127.0.0.1 https://alyans-em.ru/robots.txt
openssl s_client -connect 127.0.0.1:443 -servername alyans-em.ru </dev/null 2>/dev/null | openssl x509 -noout -subject -enddate
```
и сверка соседей (шаг 1).

**Ожидается:**
- `nginx -t` — `syntax is ok`, `test is successful`;
- `version.txt` равен `current-sha`;
- главная по https — `200`;
- `https://www.alyans-em.ru/` — `301 https://alyans-em.ru/`;
- `http://alyans-em.ru/` и `http://www.alyans-em.ru/` — `301 https://alyans-em.ru/`;
- несуществующий путь — `404`;
- в `robots.txt` есть строка `Allow: /`;
- сертификат по SNI — `CN = alyans-em.ru`, `notAfter` — тот же, что у самоподписанного в шаге 9;
- соседи — как в эталоне шага 1.

**Откат:**
```
sudo rm /etc/nginx/sites-enabled/alyans-em.ru
sudo nginx -t && sudo systemctl reload nginx
sleep 2
```
и сверка соседей с эталоном шага 1.

---

## Шаг 11. DNS

**Где:** Яндекс 360 — кабинет организации → Домены → `alyans-em.ru` → Управлять DNS-записями. Делает автор.

- **Изменить** существующую A-запись `@`: адрес прежней машины → `45.90.33.71` (2026-12-04 — с `137.22.148.13`).
- **Изменить** существующую A-запись `www`: так же.
- **Вторые A-записи не добавлять** — две записи будут раздаваться по очереди.
- MX, TXT, CNAME `mail`, A `dev` — не трогать.

**Шаг 12 — сразу за DNS, без паузы.** До него prod-bg1 отдаёт по https самоподписанный сертификат: у посетителей, которых DNS уже привёл на prod-bg1, — ошибка сертификата. Простой длится, пока не выпущен сертификат Let's Encrypt; пока кэши расходятся, часть посетителей ещё попадает на прежнюю машину, и её таймер продолжает выкладывать `prod`. (Со вторым вариантом шага 9 простоя https нет.)

Проверка на prod-bg1:
```
getent hosts alyans-em.ru
getent hosts www.alyans-em.ru
```

**Ожидается:** оба — `45.90.33.71`. Если отдаёт старый адрес — подождать TTL, повторить, затем сразу шаг 12. **Проверка почты — письмо на адрес домена и ответ с него** — после шага 12; без неё шаг 11 не закрыт.

**Откат:** вернуть A-записи `@` и `www` на адрес прежней машины — она работает до шага 15. **Если certbot в шаге 12 отказал — откат DNS немедленно:** prod-bg1 без сертификата Let's Encrypt держит посетителей на ошибке сертификата.

---

## Шаг 12. Новый сертификат на prod-bg1

**Где:** prod-bg1. Сразу после шага 11, без паузы: Let's Encrypt проверяет домен по http, запрос должен прийти на prod-bg1.

Выпуск:
```
cd /
sudo certbot certonly --webroot -w /var/www/letsencrypt -d alyans-em.ru -d www.alyans-em.ru --deploy-hook "systemctl reload nginx"
sudo ls -l /etc/letsencrypt/live/alyans-em.ru/
sudo openssl x509 -in /etc/letsencrypt/live/alyans-em.ru/fullchain.pem -noout -subject -enddate
sudo grep -E '^(authenticator|webroot_path|renew_hook)' /etc/letsencrypt/renewal/alyans-em.ru.conf
```
**Ожидается:** certbot — `Successfully received certificate`; в `live/alyans-em.ru/` — `fullchain.pem` и `privkey.pem`; `subject` — `CN = alyans-em.ru`, `notAfter` — примерно через 90 дней; в `renewal/alyans-em.ru.conf` — `authenticator = webroot`, `webroot_path = /var/www/letsencrypt`, `renew_hook = systemctl reload nginx`. Иначе — стоп и **немедленный откат DNS** (шаг 11): на prod-bg1 по-прежнему самоподписанный, vhost не тронут.

Замена самоподписанных файлов симлинками — сначала их копия в `/root` на время шага (со вторым вариантом шага 9 в копии — перенесённые файлы):
```
sudo install -d -o root -g root -m 700 /root/alyans-em.ru.selfsigned
sudo cp -p /etc/ssl/alyans-em.ru/fullchain.pem /etc/ssl/alyans-em.ru/privkey.pem /root/alyans-em.ru.selfsigned/
sudo ln -sfn /etc/letsencrypt/live/alyans-em.ru/fullchain.pem /etc/ssl/alyans-em.ru/fullchain.pem
sudo ln -sfn /etc/letsencrypt/live/alyans-em.ru/privkey.pem /etc/ssl/alyans-em.ru/privkey.pem
sudo ls -l /etc/ssl/alyans-em.ru
sudo nginx -t && sudo systemctl reload nginx
sleep 2
```

Проверки:
```
openssl s_client -connect 127.0.0.1:443 -servername alyans-em.ru </dev/null 2>/dev/null | openssl x509 -noout -issuer -subject -enddate
curl -fsS https://alyans-em.ru/version.txt
sudo cat /var/lib/alyans-deploy/state/current-sha
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' https://www.alyans-em.ru/
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' http://alyans-em.ru/
sudo certbot renew --dry-run
systemctl list-timers --all | grep -i certbot
```
и сверка соседей (шаг 1).

**Ожидается:**
- в `/etc/ssl/alyans-em.ru` — два симлинка (`lrwxrwxrwx … -> /etc/letsencrypt/live/alyans-em.ru/…`), обычных файлов нет;
- `nginx -t` — `test is successful`;
- сертификат по SNI — новый: `issuer` — `O = Let's Encrypt` (2026-12-04 — `CN = YE1`), `notAfter` тот же, что у `live/` выше;
- `version.txt` (уже по DNS) равен `current-sha`; `www` по https — `301 https://alyans-em.ru/`; `http` — `301 https://alyans-em.ru/`;
- `renew --dry-run` — успех для всех сертификатов машины;
- таймер `certbot.timer` в списке;
- соседи — как в эталоне шага 1.

Если всё сошлось — копия самоподписанного удаляется:
```
sudo rm -r /root/alyans-em.ru.selfsigned
sudo ls -la /root | grep alyans-em.ru || echo "копий нет"
```
**Ожидается:** `копий нет`. В `/etc/ssl/alyans-em.ru` — только симлинки.

**Откат** (до удаления копии). Сначала убираются симлинки: `cp` поверх симлинка писал бы в файл certbot, на который тот указывает.
```
sudo rm /etc/ssl/alyans-em.ru/fullchain.pem /etc/ssl/alyans-em.ru/privkey.pem
sudo cp -p /root/alyans-em.ru.selfsigned/fullchain.pem /root/alyans-em.ru.selfsigned/privkey.pem /etc/ssl/alyans-em.ru/
sudo ls -l /etc/ssl/alyans-em.ru
sudo nginx -t && sudo systemctl reload nginx
sleep 2
```
и сверка соседей. Выпущенный сертификат — `sudo certbot delete --cert-name alyans-em.ru`. Вернётся самоподписанный — посетителям снова ошибка сертификата, поэтому вместе с этим откатом — откат DNS (шаг 11), пока прежняя машина работает.

---

## Шаг 13. Таймер

**Где:** prod-bg1.

```
sudo systemctl enable --now alyans-release.timer
systemctl list-timers --all | grep -i alyans
```
Через 2–3 минуты:
```
sudo journalctl -u alyans-release -n 20 --no-pager
```

**Ожидается:** таймер `alyans-release.timer` в списке, следующий запуск в пределах 2 минут; в журнале — `alyans-release: prod не изменился (…) — выход`, в скобках хеш prod из шага 5.

С этого шага `prod` выкладывают обе машины — прежняя и prod-bg1; DNS смотрит на prod-bg1. Так до шага 15.

**Откат:** `sudo systemctl disable --now alyans-release.timer`.

---

## Шаг 14. Проверка цепочки

**Где:** GitHub в браузере, затем prod-bg1.

Автор сливает открытый PR main → prod. Через 2–4 минуты:
```
curl -fsS https://alyans-em.ru/version.txt
sudo journalctl -u alyans-release -n 5 --no-pager
sudo cat /var/lib/alyans-deploy/state/current-sha
getent hosts alyans-em.ru
```

**Ожидается:** `version.txt` (по DNS) равен новому хешу `prod` в GitHub (merge-коммит PR); последняя строка журнала — `alyans-release: готово: ` и тот же хеш; `current-sha` — тот же хеш; `getent` — `45.90.33.71`.

**Откат:** аварийный откат ниже — на предыдущий релиз.

---

## Шаг 15. Снятие прежней машины

**Только после шага 14.** На прежней машине нет ничего нужного: данных у сайта нет, всё в репозитории.

**На прежней машине** (обычный sudo):
```
sudo systemctl disable --now alyans-release.timer
sudo systemctl list-timers --all | grep alyans || echo "таймеров alyans нет"
```
**Ожидается:** `таймеров alyans нет`.

**Если машину отключают — остановка таймера необязательна, достаточно удалить deploy key:** без ключа таймер не может забрать `prod` из GitHub и ничего не выкладывает, а DNS на неё уже не смотрит.

**GitHub:** `SeregaCh/alyans-site` → Settings → Deploy keys — удалить ключ прежней машины. **Ожидается:** в списке остался ключ `alyans-site ro (prod-bg1 45.90.33.71)`.

**Хостер прежней машины:** автор отключает её в панели.

2026-12-04 прежней машиной был prod-ru1: таймер на нём не останавливали, ключ `alyans-site ro (prod-ru1 137.22.148.13)` удалён из GitHub, отключение запрошено в AdminVPS; `docs/runbooks/prod-ru1.md` с этого дня — исторический.

**Откат:** до отключения машины — `sudo systemctl enable --now alyans-release.timer` на ней и её ключ добавить в Deploy keys заново; после отключения — не требуется: прод на prod-bg1.

---

## Выкладка застряла на failed-sha

**Где:** prod-bg1. Упавший хеш таймер больше не собирает — ждёт новый коммит в `prod`. Если провал был случайным (сеть, реестр npm), тот же хеш можно выложить повторно.

**Как увидеть:**
```
sudo journalctl -u alyans-release -n 30 --no-pager
```
В журнале на каждом запуске — строка `alyans-release: … уже проваливался — ждём новый коммит в prod`; выше по журналу — причина провала (строки `ОШИБКА`).

**Повтор того же хеша** — убедиться, что причина случайная, затем:
```
sudo -u alyans-deploy rm /var/lib/alyans-deploy/state/failed-sha
```
Следующий запуск таймера (до 2 минут) соберёт хеш заново; итог — в `sudo journalctl -u alyans-release`.

Если причина в самом коммите — `failed-sha` не трогать: исправление идёт через `main` → PR → `prod`.

---

## Аварийный откат

**Где:** prod-bg1, из каталога `/`. На релиз, предшествующий текущему по времени:
```
cd /
sudo -u alyans-deploy /usr/local/lib/alyans-deploy/rollback.sh
```
На конкретный релиз (полный хеш из `sudo ls /var/www/alyans/prod/releases`):
```
cd /
sudo -u alyans-deploy /usr/local/lib/alyans-deploy/rollback.sh 8e142bb209f5896eb05bef2b32b8ec139be33af4
```

**Что увидеть после:**
- последняя строка — `alyans-rollback: аварийный откат на … — version.txt совпал`, на месте `…` хеш релиза;
- `curl -fsS --resolve alyans-em.ru:443:127.0.0.1 https://alyans-em.ru/version.txt` — тот же хеш;
- `sudo journalctl -t alyans-release -n 5 --no-pager` — строка `аварийный откат на` с тем же хешем.

`current-sha` откат не меняет, поэтому таймер откатанный релиз не вернёт: он ждёт новый коммит в `prod`. Следующее слияние в `prod` выложится как обычно — исправление идёт через `main` → PR → `prod`.
