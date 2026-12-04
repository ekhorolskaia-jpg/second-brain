# Strings — the fixed prose of what bootstrap writes, in every language it writes

The templates hold the structure; this file holds their prose. **One structure, one translation
per string**: a language is a column here, never a second copy of a template — a duplicated
template desyncs the first time the structure changes.

Format, one block per key:

```
key: SOME_KEY
en: the English text
es: el texto en español
ru: текст на русском
```

- A value with several lines repeats its language prefix, one line each. `en:` with nothing after
  it is an empty line inside the value.
- A key reaches a template as `{{T_SOME_KEY}}`.
- A key without its line in the language being written falls back to `en` **and says so** on
  stderr. It never falls back in silence.
- Supported languages: `en`, `es`, `ru`. Adding one is adding its prefix to every block here.

key: OPERATOR_VOICE_POINTER
en: Voice: `account/voice/voice.md`.
es: Voz: `account/voice/voice.md`.
ru: Голос: `account/voice/voice.md`.

key: OPERATOR_PROFILE_HEADING
en: Profile
es: Perfil
ru: Профиль

key: OPERATOR_REPLY_HEADING
en: How I want to be answered
es: Cómo quiero que me contesten
ru: Как мне отвечать

key: OPERATOR_REPLY_MARK
en: **Learned with use.** This section was not asked in the interview: it is a default. Correct it
en: the first time an answer misses, and it stops being generic.
es: **Se aprende con el uso.** Esta sección no se preguntó en la entrevista: es un default. Se
es: corrige la primera vez que una respuesta no da en el clavo, y deja de ser genérica.
ru: **Настраивается в работе.** Этого не спрашивали на интервью: это значение по умолчанию. Поправь его,
ru: когда ответ первый раз промахнётся, и он перестанет быть шаблонным.

key: OPERATOR_REPLY_DEFAULT
en: - The answer first. The first three lines carry the result; the reasoning goes after, and only
en:   if it adds something.
en: - Short. A message that runs long without a document being asked for is wrong.
en: - No process narration: which files were read, what was checked, what was corrected.
es: - La respuesta primero. Las primeras tres líneas traen el resultado; el razonamiento va después,
es:   y solo si aporta.
es: - Corto. Un mensaje largo sin que se haya pedido un documento está mal.
es: - Nada de meta: qué archivos leí, qué chequeé, qué corregí.
ru: - Сначала ответ. В первых трёх строках результат; рассуждения после, и только
ru:   если они что-то добавляют.
ru: - Коротко. Длинное сообщение, когда документ не просили, — ошибка.
ru: - Без пересказа процесса: какие файлы прочитаны, что проверено, что исправлено.

key: VOICE_TITLE
en: Voice of
es: Voz de
ru: Голос:

key: VOICE_INTRO
en: The record is per channel: with no channel declared, it goes here. A channel with a personality
en: of its own becomes an identity, with its own `voice.md` in its own node.
es: El registro es por canal: sin canal declarado, entra acá. Un canal con personalidad propia se
es: vuelve una identidad, con su `voice.md` en su nodo.
ru: Голос записывается по каналам: если канал не указан, запись идёт сюда. Канал со своим характером
ru: становится отдельной личностью, со своим `voice.md` в своём узле.

key: PERSONAL_WORKSPACE_NAME
en: My workspace
es: Mi workspace
ru: Моё пространство

key: VOICE_PENDING
en: Not declared yet. The interview asks for it and takes "later" for an answer: it gets written
en: the first time something comes out sounding like someone else.
es: Todavía sin declarar. La entrevista la pregunta y acepta "después": se escribe la primera vez
es: que algo sale sonando a otra persona.
ru: Пока не указан. Интервью спрашивает о нём и принимает ответ «позже»: он запишется,
ru: когда что-то первый раз прозвучит не по-твоему.

key: ORG_OPERATOR_HERE
en: The operator here:
es: El operador acá:
ru: Оператор здесь:

key: ORG_IDENTITY_PLACEHOLDER
en: What it is, for whom, and how it makes money. Three or four lines.
es: Qué es, para quién y cómo gana plata. Tres o cuatro líneas.
ru: Что это, для кого и на чём зарабатывает. Три-четыре строки.

key: PRODUCT_IDENTITY_PLACEHOLDER
en: What it is and who it is for. Two or three lines.
es: Qué es y para quién. Dos o tres líneas.
ru: Что это и для кого. Две-три строки.

key: MEMORY_IDENTITY_PLACEHOLDER
en: What it is and what is known about it. Two or three lines.
es: Qué es y qué se sabe de esto. Dos o tres líneas.
ru: Что это и что о нём известно. Две-три строки.

key: RESOLVER_TITLE_HEAD
en: Resolver of
es: Resolver de
ru: Маршрутизатор:

key: RESOLVER_TITLE_TAIL
en: — where what gets written goes
es: — dónde va lo que se escribe
ru: — куда идёт то, что записывается

key: RESOLVER_INTRO
en: Content → destination. One row per exception: whatever the structure already answers gets no
en: row. The system writes it when something had to be decided that the structure did not answer.
en:
en: It is born with no rows.
es: Contenido → destino. Una fila por excepción: lo que la estructura ya contesta no lleva fila. Lo
es: escribe el sistema cuando hubo que decidir algo que la estructura no contestaba.
es:
es: Nace sin filas.
ru: Содержимое → куда. Одна строка на исключение: то, на что уже отвечает структура, строки не получает.
ru: Система добавляет строку, когда пришлось решать то, на что структура не отвечала.
ru:
ru: Изначально строк нет.

key: RESOLVER_TABLE_HEAD
en: | Content | Destination |
en: |---|---|
es: | Contenido | Destino |
es: |---|---|
ru: | Содержимое | Куда |
ru: |---|---|

key: RESOLVER_REFERENCES_HEADING
en: References
es: Referencias
ru: Ссылки

key: RESOLVER_REFERENCES_INTRO
en: What this node uses from outside, by path. If the agent cannot reach it, it says so instead of
en: assuming.
es: Lo que este nodo usa de afuera, por ruta. Si el agente no lo alcanza, lo dice en vez de asumir.
ru: Что этот узел берёт снаружи, по пути. Если агент не может туда добраться, он говорит об этом, а не
ru: додумывает.

key: ROOT_RESOLVER_TITLE
en: Root resolver — origin: personal
es: Resolver de la raíz — origen: personal
ru: Корневой маршрутизатор — источник: personal

key: ROOT_RESOLVER_INTRO
en: Capability → tool. The operator's rows go here: what the product does not route, or what they
en: would rather route differently. They win over the product's rows when both cover the same
en: capability.
en:
en: It is born with no rows. A row goes in when a competent agent would have chosen wrong without
en: it, and comes out when it is systematically ignored.
es: Capacidad → herramienta. Acá van las filas del operador: lo que el producto no rutea, o lo que
es: prefiere rutear distinto. Ganan sobre las filas del producto cuando las dos cubren la misma
es: capacidad.
es:
es: Nace sin filas. Una fila entra cuando un agente competente habría elegido mal sin ella, y sale
es: cuando se la ignora sistemáticamente.
ru: Возможность → инструмент. Сюда идут строки оператора: то, что продукт не маршрутизирует, или то, что
ru: он хочет направлять иначе. Они важнее строк продукта, когда обе описывают одну и ту же
ru: возможность.
ru:
ru: Изначально строк нет. Строка добавляется, когда толковый агент без неё выбрал бы неправильно,
ru: и убирается, когда её постоянно игнорируют.

key: ROOT_RESOLVER_TABLE_HEAD
en: | Capability | Tool | Path |
en: |---|---|---|
es: | Capacidad | Herramienta | Ruta |
es: |---|---|---|
ru: | Возможность | Инструмент | Путь |
ru: |---|---|---|

key: BACKLOG_TITLE
en: Backlog of
es: Backlog de
ru: Бэклог:

key: BACKLOG_INTRO
en: What is missing and belongs to no initiative. One line per task: nothing is left with no state,
en: and whatever is postponed carries the date it comes back.
es: Lo que falta y no es de ninguna iniciativa. Una línea por tarea: nada queda sin estado y lo
es: postergado lleva la fecha en la que resurge.
ru: Что осталось сделать и не относится ни к одной инициативе. Одна строка на задачу: у каждой есть статус,
ru: а у отложенной — дата, когда она вернётся.

key: FIRST_COMMIT
en: the brain is born
es: nace el brain
ru: мозг родился

key: NOTE_FOR_LATER_QUESTION
en: Should I note it down for later?
es: ¿Te lo anoto para después?
ru: Записать на потом?

key: NOTE_FOR_LATER_STEP
en: Pending step: %s
es: Paso pendiente: %s
ru: Отложенный шаг: %s

key: NOTE_FOR_LATER_NOTHING
en: Nothing was written: the step is noted down only if you say yes.
es: No se anotó nada: el paso se anota solo si decís que sí.
ru: Ничего не записано: шаг запишется, только если ты скажешь «да».

key: PACK_TASK
en: Product Builder pack pending: install it from the brain folder with
es: Pack Product Builder pendiente: instalarlo desde la carpeta del brain con
ru: Пакет Product Builder не установлен: установи его из папки мозга командой

key: SESSION_WAITING_TITLE
en: Waiting for your decision
es: Espera tu decisión
ru: Ждёт твоего решения

key: SESSION_WAITING_EMPTY
en: nothing is waiting on you
es: nada espera tu decisión
ru: ничего не ждёт тебя

key: SESSION_INPROGRESS_TITLE
en: In progress
es: En curso
ru: В работе

key: SESSION_INPROGRESS_EMPTY
en: nothing in progress
es: nada en curso
ru: ничего в работе

key: SESSION_QUEUE_TITLE
en: Queued
es: En cola
ru: В очереди

key: SESSION_CHECKS_TITLE
en: Checks
es: Chequeos
ru: Проверки

key: SESSION_CHECKS_EMPTY
en: no findings
es: sin hallazgos
ru: замечаний нет

key: SESSION_MORE
en: and %s more
es: y %s más
ru: и ещё %s

key: SESSION_CHECK_UNCOMMITTED
en: uncommitted: %s files · %s
es: sin commitear: %s archivos · %s
ru: не закоммичено: %s файлов · %s

key: SESSION_CHECK_NO_TREE
en: missing tree.md — the scan does not know which paths to walk
es: falta tree.md — el barrido no sabe qué rutas recorrer
ru: нет tree.md — сканер не знает, какие пути обходить

key: SESSION_CHECK_LANGUAGE_NOT_DECLARED
en: language not declared in account/operator.md — assuming en
es: language: no declarado en account/operator.md — se asume en
ru: язык не указан в account/operator.md — считаем, что en

key: SESSION_CHECK_MOUNTS_TABLE_MISSING
en: declared table not found: %s — the scan covers only the brain
es: tabla declarada no encontrada: %s — el arranque cubre solo el brain
ru: указанная таблица не найдена: %s — сканер проходит только по мозгу

key: SESSION_CHECK_MOUNT_ROW_UNREADABLE
en: unreadable row: %s — could not read the mount
es: fila ilegible: %s — no se pudo leer el montaje
ru: нечитаемая строка: %s — не удалось прочитать подключение

key: SESSION_CHECK_MOUNT_UNREACHED
en: mount not reached: %s — declared at %s, no local checkout
es: montaje no alcanzado: %s — declarado en %s, sin checkout local
ru: подключение недоступно: %s — указано в %s, локальной копии нет

key: SESSION_CHECK_MISSING_FILE
en: missing %s
es: falta %s
ru: нет %s

key: SESSION_READ_MISSING
en: missing: %s
es: falta: %s
ru: нет: %s

key: SESSION_READ_TREE_DECLARE_FAILED
en: could not write tree.md: recall will not find %s until the line is added by hand
es: no se pudo escribir tree.md: recall no va a encontrar %s hasta que se agregue la línea a mano
ru: не удалось записать tree.md: recall не найдёт %s, пока строку не добавят вручную

key: SESSION_IDENTITY_DIAG
en: identity %s/%s · resolver %s rows
es: identidad %s/%s · resolver %s filas
ru: описание %s/%s · маршрутизатор %s строк

key: SESSION_IDENTITY_SIMPLE
en: identity %s/%s
es: identidad %s/%s
ru: описание %s/%s

key: SESSION_WAITING_IDENTITY_OVER
en: %s — %s · summarize the history or split into context/
es: %s — %s · resumir la historia o partir a context/
ru: %s — %s · сократи историю или вынеси часть в context/

key: SESSION_WAITING_GLOSSARY_OVER
en: %s — %s/%s lines · loaded whole at every start: trim it or split it
es: %s — %s/%s líneas · se carga entero en cada arranque: recortarlo o partirlo
ru: %s — %s/%s строк · загружается целиком при каждом старте: сократи или раздели

key: SESSION_CHECK_ROLE_NOT_ACTIVATED
en: %s: %s — the role does not activate
es: %s: %s — el rol no se activa
ru: %s: %s — роль не включается

key: SESSION_CHECK_CAPABILITY_MISSING
en: capability not installed: position role "%s"%s
es: capacidad no instalada: rol de posición "%s"%s
ru: возможность не установлена: роль «%s»%s

key: SESSION_UNKNOWN_STATUS
en: unknown status: %s
es: estado desconocido: %s
ru: неизвестный статус: %s

key: SESSION_MISSING_HORIZON
en: no horizon
es: sin horizon
ru: без горизонта

key: SESSION_MISSING_STATUS
en: no status
es: sin status
ru: без статуса

key: SESSION_MISSING_ABOUT
en: no about
es: sin about
ru: без about

key: SESSION_UNCLASSIFIED
en: unclassified (%s): %s
es: sin clasificar (%s): %s
ru: не разобрано (%s): %s

key: SESSION_WAITING_GATE
en: waiting %s
es: espera %s
ru: ждёт %s

key: SESSION_WAITING_YOU
en: waiting on you
es: te espera a vos
ru: ждёт тебя

key: SESSION_BLOCKED_WITH_REASON
en: blocked: %s
es: trabada: %s
ru: заблокировано: %s

key: SESSION_BLOCKED
en: blocked
es: trabada
ru: заблокировано

key: SESSION_WAITING_ON
en: waiting on %s
es: espera a %s
ru: ждёт %s

key: SESSION_NO_HORIZON_LABEL
en: no horizon
es: sin horizonte
ru: без горизонта

key: SESSION_NO_STATUS_LABEL
en: no status
es: sin estado
ru: без статуса

key: SESSION_ROUTE_NOT_REACHED
en: %s:%s — not reached: %s
es: %s:%s — no se alcanza: %s
ru: %s:%s — недоступно: %s

key: SESSION_OUTSIDE_TREE
en: no glob in tree.md reaches (%s): %s
es: ningún glob de tree.md alcanza (%s): %s
ru: ни один glob в tree.md не доходит до (%s): %s

key: SESSION_BACKLOG_READY
en: backlog: %s ready of %s pending
es: backlog: %s listas de %s pendientes
ru: бэклог: %s готово из %s в ожидании

key: SESSION_BACKLOG_OUTSIDE_INITIATIVE
en: backlog outside an initiative: %s — %s tasks
es: backlog fuera de una iniciativa: %s — %s tareas
ru: бэклог вне инициативы: %s — задач: %s

key: SESSION_OLD_MARKER_LINE
en: (line %s)
es: (línea %s)
ru: (строка %s)

key: SESSION_CHECK_ROOT_WORK
en: root work: %s files — migrate-root.sh moves it to workspaces/personal
es: trabajo en la raíz: %s archivos — migrate-root.sh lo mueve a workspaces/personal
ru: работа в корне: %s файлов — migrate-root.sh перенесёт их в workspaces/personal

key: MIGRATE_ROOT_MOUNTS_STOP
en: A mounted repo names a root path that this migration would move. Nothing was moved. A repo is code: the brain never edits it. Read every line below. If any of them must keep working, fix it in that repo first. If they can all stay as they are (the repo's own history, or a fixture that only shares the name), run again with --mounts-reviewed.
es: Un repo montado nombra una ruta de la raíz que esta migración movería. No se movió nada. Un repo es código: el brain nunca lo edita. Leé cada línea de abajo. Si alguna tiene que seguir funcionando, arreglala primero en ese repo. Si todas pueden quedar como están (la historia del propio repo, o un fixture que solo comparte el nombre), corré de nuevo con --mounts-reviewed.
ru: Подключённый репозиторий ссылается на путь в корне, который эта миграция перенесёт. Ничего не перенесено. Репозиторий — это код: мозг его никогда не редактирует. Прочитай все строки ниже. Если какая-то из них должна продолжать работать, сначала исправь её в том репозитории. Если всё можно оставить как есть (собственная история репозитория или файл, у которого просто совпадает имя), запусти снова с --mounts-reviewed.

key: MIGRATE_ROOT_MOUNTS_REVIEWED
en: Mounted repos that name a moved path — reviewed with --mounts-reviewed, left as they are:
es: Repos montados que nombran una ruta movida — revisados con --mounts-reviewed, quedan como están:
ru: Подключённые репозитории, которые ссылаются на перенесённый путь, — проверены с --mounts-reviewed и оставлены как есть:

key: SESSION_INBOX_UNCLASSIFIED
en: inbox: %s unclassified
es: inbox: %s sin clasificar
ru: входящие: не разобрано %s

key: SESSION_ORG_NOT_FOUND
en: the workspace "%s" does not exist. Here's what there is:
es: el espacio de trabajo "%s" no existe. Los que hay:
ru: пространства «%s» нет. Вот какие есть:

key: SESSION_ORG_NOT_NAMED
en: no workspace named. Here's what there is:
es: no se nombró ningún espacio de trabajo. Los que hay:
ru: пространство не указано. Вот какие есть:

key: SESSION_NO_ORGS
en: (none)
es: (ninguno)
ru: (нет)

key: SESSION_NODE_COUNT
en: %s nodes · %s
es: %s nodos · %s
ru: узлов: %s · %s

key: INSTALL_VERSION_LINE
en: AI First OS v%s
es: AI First OS v%s
ru: Second Brain (AI First OS) v%s

key: INSTALL_FOREIGN_CONTRACT
en: error: this brain already has rules files that are not the product's: %s. Nothing was changed. Run it again with --adopt: their content is appended to account/operator.md, the foreign files are removed and the product's links take their place.
es: error: este brain ya tiene archivos de reglas que no son los del producto: %s. No se cambió nada. Volvé a correrlo con --adopt: su contenido se agrega a account/operator.md, los archivos ajenos se borran y los enlaces del producto quedan en su lugar.
ru: ошибка: в этом мозге уже есть файлы правил, которые не относятся к продукту: %s. Ничего не изменено. Запусти снова с --adopt: их содержимое добавится в account/operator.md, чужие файлы удалятся, а на их место встанут ссылки продукта.

key: INSTALL_ADOPT_NEEDS_OPERATOR
en: error: --adopt appends the foreign rules to %s and that file is not there yet. Nothing was changed. Run the bootstrap first (core/lib/bootstrap.sh), then run the installer again with --adopt.
es: error: --adopt agrega las reglas ajenas a %s y ese archivo todavía no existe. No se cambió nada. Corré primero el bootstrap (core/lib/bootstrap.sh) y después el instalador de nuevo con --adopt.
ru: ошибка: --adopt добавляет чужие правила в %s, а этого файла ещё нет. Ничего не изменено. Сначала запусти установку мозга (core/lib/bootstrap.sh), потом снова установщик с --adopt.

key: INSTALL_ADOPT_NOT_A_FILE
en: error: %s does not lead to a readable file (it is a folder, a broken link or an unreadable file), so it cannot be adopted. Nothing was changed. Fix it by hand and run the installer again.
es: error: %s no lleva a un archivo legible (es una carpeta, un enlace roto o un archivo sin permiso de lectura), así que no se puede adoptar. No se cambió nada. Arreglalo a mano y volvé a correr el instalador.
ru: ошибка: %s не ведёт к читаемому файлу (это папка, битая ссылка или нечитаемый файл), поэтому его нельзя принять. Ничего не изменено. Исправь вручную и запусти установщик снова.

key: INSTALL_ADOPTED_HEADING
en: Rules adopted from the files that were here before
es: Reglas adoptadas de los archivos que había antes
ru: Правила, перенесённые из файлов, которые были здесь раньше

key: INSTALL_ADOPTED_NOTICE
en: notice: the rules that were in the brain were appended to %s; the foreign files were removed.
es: aviso: las reglas que había en el brain se agregaron a %s; los archivos ajenos se borraron.
ru: внимание: правила, которые были в мозге, добавлены в %s; чужие файлы удалены.

key: INSTALL_CONTRACT_LOCKED
en: contract: read-only (installed copy of the product). Your own rules go in account/operator.md.
es: contrato: en solo lectura (copia instalada del producto). Tus reglas propias van en account/operator.md.
ru: контракт: только для чтения (установленная копия продукта). Свои правила пиши в account/operator.md.

key: INSTALL_CONTRACT_NOT_LOCKED
en: contract: could NOT be made read-only (installed copy of the product, the permission change did not hold). Your own rules go in account/operator.md; do not edit the contract.
es: contrato: NO se pudo dejar en solo lectura (copia instalada del producto, el cambio de permiso no quedó). Tus reglas propias van en account/operator.md; no edites el contrato.
ru: контракт: НЕ удалось сделать только для чтения (установленная копия продукта, права не изменились). Свои правила пиши в account/operator.md; контракт не редактируй.

key: INSTALL_CONTRACT_DEV
en: contract: left editable (development checkout of the product, it has .git).
es: contrato: queda editable (checkout de desarrollo del producto, tiene .git).
ru: контракт: оставлен редактируемым (рабочая копия продукта для разработки, в ней есть .git).

key: FM_NO_FRONTMATTER
en: no frontmatter
es: sin frontmatter
ru: нет frontmatter

key: FM_UNCLOSED
en: frontmatter left open
es: frontmatter sin cerrar
ru: frontmatter не закрыт

key: FM_TOO_LONG
en: frontmatter too long
es: frontmatter demasiado largo
ru: frontmatter слишком длинный

key: BACKLOG_OLD_MARKER
en: old-format marker: %s
es: marcador en formato viejo: %s
ru: метка в старом формате: %s

key: OLD_KEY_LINE
en: old key: %s → %s
es: clave vieja: %s → %s
ru: старый ключ: %s → %s

key: DECISION_CONTEXT_HEADING
en: Context and Problem Statement
es: Contexto y problema
ru: Контекст и постановка проблемы

key: DECISION_OPTIONS_HEADING
en: Considered Options
es: Opciones consideradas
ru: Рассмотренные варианты

key: DECISION_OUTCOME_HEADING
en: Decision Outcome
es: Resultado de la decisión
ru: Решение

key: DECISION_MORE_HEADING
en: More Information
es: Más información
ru: Подробнее

key: DECISION_REPLACES_LABEL
en: Replaces
es: Reemplaza a
ru: Заменяет

key: DECISION_REVISIT_LABEL
en: Revisit if
es: Revisar si
ru: Пересмотреть, если

key: BACKUP_TASK
en: Remote backup pending: create the account at github.com (the operator creates it, never the agent), run `gh auth login`, and then ask any session to run `.os/core/lib/remote-backup.sh --brain .`
es: Respaldo remoto pendiente: crear la cuenta en github.com (la crea el operador, nunca el agente), correr `gh auth login`, y después pedirle a cualquier sesión que corra `.os/core/lib/remote-backup.sh --brain .`
ru: Удалённая резервная копия не настроена: создай аккаунт на github.com (его создаёт оператор, никогда не агент), выполни `gh auth login`, а потом попроси любую сессию запустить `.os/core/lib/remote-backup.sh --brain .`

key: BACKUP_WHERE_QUESTION
en: Where should the remote backup of your brain live? It is a private copy outside this computer. If your brain will hold your company's information, use the service your company approved.
es: ¿Dónde querés el respaldo remoto de tu brain? Es una copia privada fuera de esta computadora. Si tu brain va a tener información de tu empresa, usá el servicio que tu empresa aprobó.
ru: Где хранить удалённую копию твоего мозга? Это приватная копия вне этого компьютера. Если в мозге будет информация твоей компании, используй сервис, который одобрила компания.

key: BACKUP_OPTION_GITHUB
en: GitHub
es: GitHub
ru: GitHub

key: BACKUP_OPTION_BITBUCKET
en: Bitbucket
es: Bitbucket
ru: Bitbucket

key: BACKUP_OPTION_OTHER
en: Another service — GitLab, Azure DevOps or your company's server
es: Otro servicio — GitLab, Azure DevOps o el servidor de tu empresa
ru: Другой сервис — GitLab, Azure DevOps или сервер твоей компании

key: BACKUP_OPTION_NONE
en: None for now — the local backup keeps working
es: Ninguno por ahora — el respaldo local sigue funcionando
ru: Пока никакой — локальная копия продолжает работать

key: BACKUP_TASK_GENERIC
en: Remote backup pending on %s: create an empty private repository there (the operator creates it, never the agent), then ask any session to connect it with `git remote add origin <repository address>` and `git push -u origin HEAD`.
es: Respaldo remoto pendiente en %s: crear ahí un repositorio privado y vacío (lo crea el operador, nunca el agente), y después pedirle a cualquier sesión que lo conecte con `git remote add origin <dirección del repositorio>` y `git push -u origin HEAD`.
ru: Удалённая копия на %s не настроена: создай там пустой приватный репозиторий (его создаёт оператор, никогда не агент), потом попроси любую сессию подключить его командами `git remote add origin <адрес репозитория>` и `git push -u origin HEAD`.

key: BACKUP_SERVICE_OTHER
en: the service you chose
es: el servicio que elegiste
ru: выбранном сервисе

key: BACKUP_NONE
en: No remote backup for now. The local backup keeps working, and nothing was noted down.
es: Sin respaldo remoto por ahora. El respaldo local sigue funcionando y no se anotó nada.
ru: Пока без удалённой копии. Локальная копия продолжает работать, ничего не записано.

key: PACK_OFFER_QUESTION
en: The craft on top —discovery, the metric brief, the interview that writes a product's strategic layer— travels in a pack of skills. Install it now?
es: El oficio de arriba —discovery, el brief de métricas, la entrevista que escribe la capa estratégica de un producto— viaja en un pack de skills. ¿Lo instalo ahora?
ru: Продвинутые навыки — исследования, бриф по метрикам, интервью, которое пишет стратегию продукта, — идут отдельным пакетом скиллов. Установить сейчас?

key: PACK_OPTION_INSTALL
en: Install — downloads the pack into this brain, with no other confirmation
es: Instalar — baja el pack a este brain, sin otra confirmación
ru: Установить — пакет скачается в этот мозг без дополнительных подтверждений

key: PACK_OPTION_LATER
en: Later — everything else works without it, and nothing is noted down
es: Después — todo lo demás funciona sin él, y no se anota nada
ru: Позже — всё остальное работает без него, ничего не записывается

key: OBSIDIAN_LOOK_QUESTION
en: Do you read your brain in Obsidian? I can leave it with the AI First OS look: icons, covers, colors and margins. It changes how it looks in Obsidian and nothing you wrote.
es: ¿Leés tu cerebro en Obsidian? Puedo dejarlo con la apariencia de AI First OS: íconos, portadas, colores y márgenes. Cambia cómo se ve en Obsidian y nada de lo que escribiste.
ru: Ты читаешь свой мозг в Obsidian? Могу оформить его в стиле AI First OS: иконки, обложки, цвета и отступы. Меняется только вид в Obsidian, твои записи остаются как есть.

key: OBSIDIAN_LOOK_OPTION_APPLY
en: Apply it
es: Aplicarla
ru: Оформить

key: OBSIDIAN_LOOK_OPTION_NO
en: No, thanks
es: No, gracias
ru: Нет, спасибо

key: OBSIDIAN_LOOK_ALREADY_APPLIED
en: The look is already applied: nothing changed. It is turned off from Obsidian's settings.
es: La apariencia ya está aplicada: no cambió nada. Se apaga desde los ajustes de Obsidian.
ru: Оформление уже применено: ничего не изменилось. Отключить его можно в настройках Obsidian.

key: CHOICE_REPLY_WITH_NUMBER
en: Reply with the number.
es: Contestá con el número.
ru: Ответь номером.

key: REPO_INTRO
en: The body of an initiative: the specs, the decisions and the as-built of what gets built here.
en: The head —what it is for and what state it is in— lives in the brain that mounted this repo.
en: This repo reads on its own: nothing here assumes the brain is within reach.
es: El cuerpo de una iniciativa: las specs, las decisiones y el as-built de lo que se construye acá.
es: La cabeza —para qué es y en qué estado está— vive en el brain que montó este repo. Este repo se
es: lee solo: nada de acá asume que el brain esté al alcance.
ru: Тело инициативы: спецификации, решения и описание того, что здесь построено.
ru: Голова — зачем это и в каком состоянии — живёт в мозге, который подключил этот репозиторий.
ru: Репозиторий читается сам по себе: ничто здесь не предполагает, что мозг под рукой.

key: REPO_LAYOUT_HEADING
en: Where each thing lives
es: Dónde está cada cosa
ru: Где что лежит

key: REPO_LAYOUT
en: | Question | Where | Lifecycle |
en: |---|---|---|
en: | How it is built | `ARCHITECTURE.md` (the as-built) | Live, overwritten |
en: | What is going to change, and why | `intents/` | Transient: accepted or rejected by a person before the spec |
en: | What is missing | `specs/` (+ `done/`) | Transient |
en: | How a capability works today | `capabilities/` (one file per capability) | Live, kept by the merge |
en: | What was decided and why | `decisions.md` | **Append-only**, never corrected |
en: | What we learned | `learnings/` | Live: updated or deleted |
en: | What broke, and why | `docs/postmortems/` | Dated, not overwritten |
en: | Research evidence | `docs/research/` | Dated, not overwritten |
en: | The check for each criterion | `evals/run.sh` | Live: one check per criterion |
es: | Pregunta | Dónde | Ciclo de vida |
es: |---|---|---|
es: | Cómo está construido | `ARCHITECTURE.md` (el as-built) | Vivo, se pisa |
es: | Qué se va a cambiar y por qué | `intents/` | Transitorio: una persona la acepta o la rechaza antes de la spec |
es: | Qué falta | `specs/` (+ `done/`) | Transitorio |
es: | Cómo funciona hoy una capacidad | `capabilities/` (un archivo por capacidad) | Vivo, lo mantiene el merge |
es: | Qué se decidió y por qué | `decisions.md` | **Append-only**, nunca se corrige |
es: | Qué aprendimos | `learnings/` | Vivo: se actualiza o se borra |
es: | Qué se rompió, y por qué | `docs/postmortems/` | Fechado, no se pisa |
es: | Evidencia de investigación | `docs/research/` | Fechada, no se pisa |
es: | El chequeo de cada criterio | `evals/run.sh` | Vivo: un chequeo por criterio |
ru: | Вопрос | Где | Жизненный цикл |
ru: |---|---|---|
ru: | Как это устроено | `ARCHITECTURE.md` (как построено) | Живой, перезаписывается |
ru: | Что изменится и почему | `intents/` | Временный: человек принимает или отклоняет до спецификации |
ru: | Чего не хватает | `specs/` (+ `done/`) | Временный |
ru: | Как возможность работает сейчас | `capabilities/` (один файл на возможность) | Живой, обновляется при слиянии |
ru: | Что решили и почему | `decisions.md` | **Только дописывается**, не исправляется |
ru: | Чему научились | `learnings/` | Живой: обновляется или удаляется |
ru: | Что сломалось и почему | `docs/postmortems/` | С датой, не перезаписывается |
ru: | Материалы исследований | `docs/research/` | С датой, не перезаписывается |
ru: | Проверка каждого критерия | `evals/run.sh` | Живой: одна проверка на критерий |

key: REPO_CAPABILITIES_RULE
en: A `feature` spec carries a `## Capability changes` section: what it adds, modifies or removes in each capability. The format and the rules are in `capabilities/README.md`.
es: Una spec `feature` trae una sección `## Capability changes`: lo que agrega, modifica o quita en cada capacidad. El formato y las reglas están en `capabilities/README.md`.
ru: Спецификация типа `feature` содержит раздел `## Capability changes`: что она добавляет, меняет или убирает в каждой возможности. Формат и правила — в `capabilities/README.md`.

key: REPO_GATES
en: - **Gate 1**: no implementation starts without an approved spec.
en: - **Gate 2**: a person decides the merge and makes it with `scripts/merge-if-green.sh <branch>`, never with
en:   a bare `git merge`. The script merges, applies the spec's capability changes, runs `evals/run.sh` over
en:   the result and undoes the merge if anything turns red. Agents work on branches, never push to `main` and
en:   never merge: `.claude/settings.json` denies them both commands.
en: - The PR carries the evidence of the evals. Whoever reviews it reports nothing they cannot quote
en:   literally with `file:line`, and nothing without naming what breaks.
es: - **Gate 1**: ninguna implementación arranca sin spec aprobada.
es: - **Gate 2**: el merge lo decide una persona y lo hace con `scripts/merge-if-green.sh <branch>`, nunca con
es:   un `git merge` a secas. El script mergea, aplica los cambios de capacidades de la spec, corre
es:   `evals/run.sh` sobre el resultado y deshace el merge si algo da rojo. Los agentes trabajan en ramas,
es:   nunca pushean a `main` ni mergean: `.claude/settings.json` les niega los dos comandos.
es: - El PR lleva la evidencia de los evals. El que lo revisa no reporta nada que no pueda citar
es:   textualmente con `archivo:línea`, ni nada sin nombrar qué se rompe.
ru: - **Барьер 1**: реализация не начинается без утверждённой спецификации.
ru: - **Барьер 2**: слияние решает и делает человек командой `scripts/merge-if-green.sh <ветка>`, никогда
ru:   простым `git merge`. Скрипт сливает, применяет изменения возможностей из спецификации, запускает `evals/run.sh`
ru:   на результате и отменяет слияние, если что-то покраснело. Агенты работают в ветках, никогда не пушат в `main` и
ru:   никогда не сливают: `.claude/settings.json` запрещает им обе команды.
ru: - В PR приложены результаты проверок. Ревьюер сообщает только то, что может процитировать
ru:   дословно с `файл:строка`, и ничего — не назвав, что именно ломается.

key: REPO_DOD
en: - The spec's criteria pass their evals, with the evidence recorded. Claiming with no evidence is
en:   not done.
en: - No regression on the critical path.
en: - No code from abandoned attempts in the diff.
en: - No secrets in code, docs or commits.
en: - `ARCHITECTURE.md` updated if it changed; new decisions in `decisions.md`; whatever serves the
en:   next time, in `learnings/`.
en: - Spec archived in `specs/done/`. Ready to ASK for the merge — never autonomous.
es: - Los criterios de la spec pasan sus evals, con la evidencia registrada. Afirmar sin evidencia no
es:   es done.
es: - Sin regresión del camino crítico.
es: - Sin código de intentos abandonados en el diff.
es: - Sin secretos en código, docs ni commits.
es: - `ARCHITECTURE.md` actualizado si cambió; decisiones nuevas en `decisions.md`; lo que sirva para
es:   la próxima vez, en `learnings/`.
es: - Spec archivada en `specs/done/`. Listo para PEDIR el merge — nunca autónomo.
ru: - Критерии спецификации проходят проверки, результаты записаны. Заявление без доказательств —
ru:   не готово.
ru: - Нет регрессий на критическом пути.
ru: - В диффе нет кода от брошенных попыток.
ru: - Нет секретов в коде, документации и коммитах.
ru: - `ARCHITECTURE.md` обновлён, если что-то изменилось; новые решения в `decisions.md`; всё, что пригодится
ru:   в следующий раз, — в `learnings/`.
ru: - Спецификация перенесена в `specs/done/`. Можно ПРОСИТЬ о слиянии — никогда не самостоятельно.

key: REPO_WRITING_HEADING
en: How it is written
es: Cómo se escribe
ru: Как писать

key: REPO_WRITING
en: **The primary reader of these documents is an agent in another session, with nothing of the
en: conversation that produced them.**
en:
en: 1. **Each rule is stated in a single place.** The other documents reference it by path.
en: 2. **Numbers and checks go isolated**, never embedded in a sentence.
en: 3. **No narrative connectors**: they do not instruct and they take up context.
en:
en: A decision has four fields and no more:
en:
en: ```
en: ## DATE · [scope] Title that states the rule, not the topic
en:
en: **What is decided**: one or two lines. The rule, with no argument.
en: **Why**: one paragraph. One.
en: **Replaces**: only if it applies, naming the previous decision.
en: **What would invalidate it**: the condition that would make it false.
en: ```
en:
en: File names, commands and code in English. The product's language rule is stated once, in the
en: constitution of the product repo that ships `.os/core` — `CLAUDE.md` at its root — and is not
en: repeated here.
es: **El lector primario de estos documentos es un agente en otra sesión, sin nada de la conversación
es: que los produjo.**
es:
es: 1. **Cada regla se enuncia en un solo lugar.** Los demás documentos la referencian por ruta.
es: 2. **Los números y los chequeos van aislados**, nunca embebidos en una oración.
es: 3. **Sin conectores narrativos**: no instruyen y ocupan contexto.
es:
es: Una decisión tiene cuatro campos y ninguno más:
es:
es: ```
es: ## FECHA · [ámbito] Título que enuncia la regla, no el tema
es:
es: **Qué se decide**: una o dos líneas. La regla, sin argumento.
es: **Por qué**: un párrafo. Uno.
es: **Reemplaza a**: solo si aplica, nombrando la decisión anterior.
es: **La invalidaría**: la condición que la haría falsa.
es: ```
es:
es: Nombres de archivo, comandos y código en inglés. La regla del idioma del producto se enuncia una
es: sola vez, en la constitución del repo del producto que publica `.os/core` —`CLAUDE.md` en su
es: raíz— y no se repite acá.
ru: **Главный читатель этих документов — агент в другой сессии, у которого нет ничего из
ru: разговора, где они появились.**
ru:
ru: 1. **Каждое правило записано в одном месте.** Остальные документы ссылаются на него по пути.
ru: 2. **Числа и проверки — отдельно**, никогда внутри предложения.
ru: 3. **Без связок для повествования**: они ничего не указывают и занимают контекст.
ru:
ru: У решения четыре поля, не больше:
ru:
ru: ```
ru: ## ДАТА · [область] Заголовок, который формулирует правило, а не тему
ru:
ru: **Что решено**: одна-две строки. Правило, без аргументов.
ru: **Почему**: один абзац. Один.
ru: **Заменяет**: только если есть, с названием прошлого решения.
ru: **Что его опровергнет**: условие, при котором оно станет неверным.
ru: ```
ru:
ru: Имена файлов, команды и код — на английском. Правило о языке продукта записано один раз, в
ru: конституции репозитория продукта, который поставляет `.os/core`, — `CLAUDE.md` в его корне, — и здесь не
ru: повторяется.

key: REPO_GOTCHAS
en: <!-- What trips you up and cannot be deduced by opening a file goes here, one line each. What an
en:      `ls` already answers does not. It is born empty on purpose. -->
es: <!-- Lo que hace tropezar y no se deduce abriendo un archivo va acá, una línea cada cosa. Lo que
es:      un `ls` ya contesta, no. Nace vacío a propósito. -->
ru: <!-- Сюда — то, на чём спотыкаются и чего не понять, открыв файл, по строке на пункт. То, на что
ru:      отвечает `ls`, сюда не пишется. Изначально пусто специально. -->

key: REPO_ARCHITECTURE_TITLE
en: Architecture (as-built)
es: Arquitectura (as-built)
ru: Архитектура (как построено)

key: REPO_ARCHITECTURE_INTRO
en: > Newborn repo: this gets written when the first implementation exists. It describes what is
en: > built, never what is planned — what is missing lives in `specs/`.
es: > Repo recién nacido: se escribe cuando exista la primera implementación. Describe lo construido,
es: > nunca lo planeado — lo que falta vive en `specs/`.
ru: > Новый репозиторий: это заполнится, когда появится первая реализация. Здесь описано то, что
ru: > построено, а не то, что планируется: чего не хватает — в `specs/`.

key: REPO_DECISIONS_TITLE
en: Decisions
es: Decisiones
ru: Решения

key: REPO_DECISIONS_INTRO
en: > Append-only: nothing here gets corrected. Four fields per decision — the format is in
en: > `CLAUDE.md`.
en: >
en: > It is born with no entries.
es: > Append-only: acá no se corrige nada. Cuatro campos por decisión — el formato está en
es: > `CLAUDE.md`.
es: >
es: > Nace sin entradas.
ru: > Только дописывается: здесь ничего не исправляют. Четыре поля на решение — формат в
ru: > `CLAUDE.md`.
ru: >
ru: > Изначально записей нет.

key: REPO_EVALS_INTRO
en: The repo's evals — one check per acceptance criterion of each spec. Run: `evals/run.sh`
es: Los evals del repo — un chequeo por criterio de aceptación de cada spec. Se corre: `evals/run.sh`
ru: Проверки репозитория — одна на каждый критерий приёмки каждой спецификации. Запуск: `evals/run.sh`

key: REPO_EVALS_SLOT
en: Each spec adds its checks here, one function per criterion, and calls them below.
es: Cada spec suma acá sus chequeos, una función por criterio, y los llama abajo.
ru: Каждая спецификация добавляет сюда свои проверки, по функции на критерий, и вызывает их ниже.

key: REPO_EVALS_SUMMARY
en: %s pass · %s fail
es: %s pasan · %s fallan
ru: %s прошло · %s упало

key: REPO_FIRST_COMMIT
en: the repo is born
es: nace el repo
ru: репозиторий родился

key: MOUNT_NOTHING_WRITTEN
en: nothing was written.
es: no se escribió nada.
ru: ничего не записано.

key: MOUNT_NO_PYTHON3
en: Python 3 is missing: install it from python.org (macOS: run `xcode-select --install`, the same command that brings git; Linux: your distro's package manager) and run this same command again. It is searched as python3, python or py -3.
es: falta Python 3: instalalo desde python.org (macOS: correr `xcode-select --install`, el mismo comando que trae git; Linux: el gestor de paquetes de la distro) y volvé a correr este mismo comando. Se busca como python3, python o py -3.
ru: Нет Python 3: установи его с python.org (macOS: выполни `xcode-select --install`, та же команда, что ставит git; Linux: менеджер пакетов твоего дистрибутива) и запусти эту же команду снова. Его ищут как python3, python или py -3.

key: PYTHON_MISSING_WARNING
en: Python 3 was not found — installing anyway. Without Python, 2 features won't be available:
es: No se encontró Python 3: la instalación sigue. Sin Python hay 2 funcionalidades que no vas a tener disponibles:
en:   • Connecting a code repository (mount-repo).
es:   • Conectar un repositorio de código (mount-repo).
en:   • Living Memory search (recall). The AI searches files as plain text instead: it can't put the
es:   • La búsqueda de Living Memory (recall). La IA busca en los archivos como texto común: no puede
en:     current version of a document above a replaced one, open the exact section, or follow what a
es:     poner la versión vigente de un documento por encima de una reemplazada, abrir la sección exacta
en:     document is about or what replaced it.
es:     ni seguir de qué trata un documento o qué lo reemplazó.
en: To get them: install Python (python.org). Nothing needs to be reinstalled.
es: Para tenerlas: instalá Python (python.org). No hace falta reinstalar nada.
ru: Python 3 не найден, установка продолжается. Без Python не будут работать 2 функции:
ru:   • Подключение репозитория с кодом (mount-repo).
ru:   • Поиск по Living Memory (recall). ИИ будет искать по файлам как по обычному тексту: не сможет
ru:     ставить актуальную версию документа выше заменённой, открывать нужный раздел
ru:     и понимать, о чём документ и что его заменило.
ru: Чтобы их включить, установи Python (python.org). Переустанавливать ничего не нужно.

key: RECALL_NO_PYTHON
en: recall needs Python 3, which is not available on this computer. Search the brain with grep instead.
es: recall necesita Python 3, que no está en esta computadora. Buscá en el cerebro con grep.
ru: recall нужен Python 3, а на этом компьютере его нет. Ищи по мозгу через grep.

key: MOUNT_SETTINGS_FAILED
en: Python 3 failed while authorizing the checkout for the agent: the mount is incomplete. Fix Python and run this same command again.
es: Python 3 falló al autorizar el checkout para el agente: el montaje quedó incompleto. Arreglá Python y volvé a correr este mismo comando.
ru: Python 3 упал, когда давал агенту доступ к копии репозитория: подключение неполное. Почини Python и запусти эту же команду снова.

key: MOUNT_HEAD_ABSOLUTE
en: the head is named relative to the brain: %s
es: la cabeza se nombra relativa al brain: %s
ru: голова указывается относительно мозга: %s

key: MOUNT_HEAD_ESCAPES
en: the head cannot leave the brain: %s
es: la cabeza no puede salir del brain: %s
ru: голова не может быть вне мозга: %s

key: MOUNT_HEAD_MISSING
en: the head does not exist: %s
en: mount-repo mounts a repo onto a head that already exists; it does not invent one.
es: no existe la cabeza: %s
es: mount-repo monta un repo sobre una cabeza que ya existe; no la inventa.
ru: головы не существует: %s
ru: mount-repo подключает репозиторий к уже существующей голове; новую он не придумывает.

key: MOUNT_HEAD_FM_BROKEN
en: %s: %s — nothing gets written over a frontmatter that cannot be understood
es: %s: %s — no se escribe sobre un frontmatter que no se entiende
ru: %s: %s — поверх непонятного frontmatter ничего не записывается

key: MOUNT_HEAD_REPO_CONFLICT
en: conflict: %s already declares repo: %s
es: conflicto: %s ya declara repo: %s
ru: конфликт: %s уже указывает repo: %s

key: MOUNT_HEAD_REPO_CONFLICT_TAIL
en: the remote asked for is %s. Which one stays belongs to the operator: nothing was written.
es: el remote pedido es %s. Cuál queda es del operador: no se escribió nada.
ru: запрошенный удалённый репозиторий — %s. Какой оставить, решает оператор: ничего не записано.

key: MOUNT_REMOTE_DOWN
en: the remote does not answer: %s
es: el remote no responde: %s
ru: удалённый репозиторий не отвечает: %s

key: MOUNT_CLONE_ROOT_DECLARED
en: the clone root was already declared: %s — that one is used and --clone-root is ignored
es: la raíz de clonado ya estaba declarada: %s — se usa esa y se ignora --clone-root
ru: папка для клонов уже указана: %s — используется она, --clone-root игнорируется

key: MOUNT_CLONE_ROOT_MISSING
en: the clone root is missing: where this machine's checkouts live.
en: It is asked once and stays written in %s. There is no default: nothing was written.
es: falta la raíz de clonado: dónde viven los checkouts de esta máquina.
es: Se pregunta una vez y queda escrita en %s. No hay default: no se escribió nada.
ru: не указана папка для клонов: где на этом компьютере лежат копии репозиториев.
ru: Её спрашивают один раз и записывают в %s. Значения по умолчанию нет: ничего не записано.

key: MOUNT_CLONE_ROOT_RELATIVE
en: the clone root belongs to the environment and goes absolute: %s
es: la raíz de clonado es del entorno y va absoluta: %s
ru: папка для клонов зависит от компьютера и указывается полным путём: %s

key: MOUNT_CLONE_ROOT_IN_BRAIN
en: the clone root falls inside the brain: %s
en: the body is cloned flat and outside. Nothing was written.
es: la raíz de clonado cae adentro del brain: %s
es: el cuerpo se clona plano y afuera. No se escribió nada.
ru: папка для клонов оказалась внутри мозга: %s
ru: тело клонируется отдельно и снаружи. Ничего не записано.

key: MOUNT_CLONE_ROOT_IN_REPO
en: the clone root falls inside another repo: %s
en: the body is cloned flat, never nested. Nothing was written.
es: la raíz de clonado cae adentro de otro repo: %s
es: el cuerpo se clona plano, nunca anidado. No se escribió nada.
ru: папка для клонов оказалась внутри другого репозитория: %s
ru: тело клонируется отдельно, никогда не вложенно. Ничего не записано.

key: MOUNT_NAME_UNDERIVABLE
en: the checkout name could not be derived from the remote: %s
es: no se pudo derivar el nombre del checkout desde el remote: %s
ru: не удалось вывести имя копии из адреса репозитория: %s

key: MOUNT_TITLE
en: Mount
es: Montaje
ru: Подключение

key: MOUNT_CHECKOUT_ALREADY
en:   checkout: it was already at %s — it is not cloned again
es:   checkout: ya estaba en %s — no se vuelve a clonar
ru:   копия: уже была в %s — повторно не клонируется

key: MOUNT_CHECKOUT
en:   checkout: %s
es:   checkout: %s
ru:   копия: %s

key: MOUNT_DEST_NOT_REPO
en: the checkout path exists and is not a repo: %s
es: la ruta del checkout existe y no es un repo: %s
ru: путь для копии существует и это не репозиторий: %s

key: MOUNT_CLONE_ROOT_UNWRITABLE
en: the clone root could not be created: %s
es: no se pudo crear la raíz de clonado: %s
ru: не удалось создать папку для клонов: %s

key: MOUNT_CLONE_FAILED
en: cloning %s into %s failed
es: falló el clonado de %s en %s
ru: не удалось клонировать %s в %s

key: MOUNT_HEAD_REPO_ALREADY
en:   %s: repo: was already there
es:   %s: repo: ya estaba
ru:   %s: repo: уже было

key: MOUNT_HEAD_REPO_WRITTEN
en:   %s: repo: %s
es:   %s: repo: %s
ru:   %s: repo: %s

key: MOUNT_HEAD_REPO_WRITE_FAILED
en: repo: could not be written into %s
es: no se pudo escribir repo: en %s
ru: repo: не удалось записать в %s

key: MOUNT_TABLE_CLONE_ROOT_ADDED
en:   %s: clone-root: %s — the table did not declare it
es:   %s: clone-root: %s — la tabla no lo declaraba
ru:   %s: clone-root: %s — в таблице его не было

key: MOUNT_TABLE_MANY_ROWS
en:   %s: %s rows: %s — the last one is used
es:   %s: %s filas: %s — se usa la última
ru:   %s: %s строк: %s — используется последняя

key: MOUNT_TABLE_LINE_LIST
en: line %s
es: línea %s
ru: строка %s

key: MOUNT_TABLE_LINE_AND
en: and
es: y
ru: и

key: MOUNT_TABLE_ROW_ALREADY
en:   %s: the row was already there (line %s)
es:   %s: la fila ya estaba (línea %s)
ru:   %s: строка уже была (строка %s)

key: MOUNT_TABLE_BORN
en:   %s was born with this piece of data
es:   %s nació con este dato
ru:   %s создан с этими данными

key: MOUNT_SETTINGS_ADDED
en:   %s: additionalDirectories: %s
es:   %s: additionalDirectories: %s
ru:   %s: additionalDirectories: %s

key: MOUNT_SETTINGS_ALREADY
en:   %s: additionalDirectories: was already there
es:   %s: additionalDirectories: ya estaba
ru:   %s: additionalDirectories: уже было

key: MOUNT_SETTINGS_INVALID
en:   %s: not valid JSON — it was not modified (%s)
es:   %s: no es JSON válido — no se modificó (%s)
ru:   %s: невалидный JSON — не изменён (%s)

key: MOUNT_GITIGNORE_DECLARED
en:   .gitignore — entry declared: %s
es:   .gitignore — entrada declarada: %s
ru:   .gitignore — добавлена запись: %s

key: MOUNT_TREE_GLOB_DECLARED
en:   tree.md — glob declared: %s
es:   tree.md — glob declarado: %s
ru:   tree.md — добавлен glob: %s

key: MOUNT_TREE_MISSING
en:   tree.md is missing — the glob "%s" was left undeclared
es:   falta tree.md — el glob "%s" quedó sin declarar
ru:   нет tree.md — glob «%s» не добавлен

key: MOUNT_NEW_HINT
en: the repo does not exist yet? --new creates it from the product's scaffold and mounts it, in a single run.
es: ¿el repo todavía no existe? --new lo crea desde la plantilla del producto y lo monta, en una sola corrida.
ru: репозитория ещё нет? --new создаст его из шаблона продукта и подключит за один запуск.

key: MOUNT_NEW_ALREADY_BORN_HINT
en: the repo is already born locally at %s: what is missing is creating the remote and pushing it.
es: el repo ya nació local en %s: falta crear el remoto y pushearlo.
ru: репозиторий уже создан локально в %s: осталось создать удалённый и запушить.

key: MOUNT_NEW_REMOTE_ALIVE
en: the remote answers: %s — there is nothing to create: it is mounted without --new.
es: el remote responde: %s — no hay nada que crear: se monta sin --new.
ru: удалённый репозиторий отвечает: %s — создавать нечего: подключается без --new.

key: MOUNT_NEW_DEST_EXISTS
en: the checkout path already exists and it is not this remote's repo: %s — --new does not write over what is already there.
es: la ruta del checkout ya existe y no es el repo de este remote: %s — --new no escribe sobre lo que ya está.
ru: путь для копии уже существует, и это не репозиторий этого адреса: %s — --new не пишет поверх существующего.

key: MOUNT_NEW_ROW_ELSEWHERE
en: %s points this remote at %s (line %s), outside the clone root — with --new the repo is born at %s. Fix the row and run it again.
es: %s apunta este remote a %s (línea %s), fuera de la raíz de clonado — con --new el repo nace en %s. Corregí la fila y volvé a correrlo.
ru: %s указывает этот репозиторий на %s (строка %s), вне папки для клонов — с --new репозиторий создаётся в %s. Исправь строку и запусти снова.

key: MOUNT_NEW_FAILED
en: the birth of the repo failed: %s
es: falló el nacimiento del repo: %s
ru: не удалось создать репозиторий: %s

key: MOUNT_NEW_CLEANED
en: what had been created in %s was removed.
es: se borró lo que se había creado en %s.
ru: то, что было создано в %s, удалено.

key: MOUNT_NEW_LEFTOVER
en: %s could not be removed: that is what the failed birth left behind.
es: no se pudo borrar %s: eso es lo que quedó del nacimiento fallido.
ru: не удалось удалить %s: это осталось после неудачного создания.

key: MOUNT_NEW_BORN
en:   born: %s — scaffold, first commit on main, origin declared
es:   nació: %s — plantilla, primer commit en main, origin declarado
ru:   создан: %s — шаблон, первый коммит в main, origin указан

key: MOUNT_NEW_ALREADY_BORN
en:   born: it was already at %s with this origin — it is not born again
es:   nació: ya estaba en %s con este origin — no vuelve a nacer
ru:   создан: уже был в %s с этим origin — повторно не создаётся

key: MOUNT_NEW_GENERIC_IDENTITY
en:   first commit signed with a generic identity — configure git (user.name, user.email) for the ones that follow
es:   primer commit firmado con una identidad genérica — configurá git (user.name, user.email) para los que siguen
ru:   первый коммит подписан общим именем — настрой git (user.name, user.email) для следующих

key: MOUNT_NEW_REMOTE_GH
en:   the remote does not exist yet: gh is authenticated — these two are run by the operator, never by this script
es:   el remoto todavía no existe: gh autenticado — estos dos los corre el operador, nunca este script
ru:   удалённого репозитория ещё нет: gh авторизован — эти две команды выполняет оператор, никогда не этот скрипт

key: MOUNT_NEW_REMOTE_GH_CREATE
en:     gh repo create %s --private
es:     gh repo create %s --private
ru:     gh repo create %s --private

key: MOUNT_NEW_REMOTE_MANUAL
en:   the remote does not exist yet: create it at your provider as %s (private), and then push it
es:   el remoto todavía no existe: crealo en tu proveedor como %s (privado), y después pusheálo
ru:   удалённого репозитория ещё нет: создай его у своего провайдера как %s (приватный), а потом запушь

key: MOUNT_NEW_REMOTE_PUSH
en:     git -C '%s' push -u origin main
es:     git -C '%s' push -u origin main
ru:     git -C '%s' push -u origin main

key: WS_LAYOUT_BOTH
en: this brain has both a `workspaces` folder and an `orgs` folder — pick one before running this command: move the one you are not keeping, or run `rename-workspaces` to adopt the current name.
es: este brain tiene una carpeta `workspaces` y una carpeta `orgs` a la vez — elegí una antes de correr este comando: movés la que no vas a usar, o corré `rename-workspaces` para adoptar el nombre actual.
ru: в этом мозге есть и папка `workspaces`, и папка `orgs` — выбери одну, прежде чем запускать эту команду: перенеси ту, что не оставляешь, или запусти `rename-workspaces`, чтобы перейти на текущее имя.

key: WS_LAYOUT_MISMATCH_WS
en: the tree (`tree.md`) declares the `workspaces` folder but this brain only has `orgs` on disk — the tree is out of sync with the folder; fix `tree.md` or the folder before running this command again.
es: el árbol (`tree.md`) declara la carpeta `workspaces` pero este brain solo tiene `orgs` en disco — el árbol quedó desincronizado de la carpeta; arreglá `tree.md` o la carpeta antes de volver a correr este comando.
ru: дерево (`tree.md`) указывает папку `workspaces`, а на диске в этом мозге есть только `orgs` — дерево не совпадает с папкой; исправь `tree.md` или папку и запусти команду снова.

key: WS_LAYOUT_MISMATCH_ORGS
en: the tree (`tree.md`) declares the `orgs` folder but this brain only has `workspaces` on disk — the tree is out of sync with the folder; fix `tree.md` or the folder before running this command again.
es: el árbol (`tree.md`) declara la carpeta `orgs` pero este brain solo tiene `workspaces` en disco — el árbol quedó desincronizado de la carpeta; arreglá `tree.md` o la carpeta antes de volver a correr este comando.
ru: дерево (`tree.md`) указывает папку `orgs`, а на диске в этом мозге есть только `workspaces` — дерево не совпадает с папкой; исправь `tree.md` или папку и запусти команду снова.

key: INSTALL_WS_OLD_NAME
en: this brain uses the previous name of the workspaces folder (`orgs/`) — it keeps working as is; to adopt the current name (`workspaces/`), run `rename-workspaces`.
es: este brain usa el nombre anterior de la carpeta de espacios de trabajo (`orgs/`) — sigue funcionando tal cual; para adoptar el nombre actual (`workspaces/`), corré `rename-workspaces`.
ru: этот мозг использует старое имя папки пространств (`orgs/`) — всё работает как есть; чтобы перейти на текущее имя (`workspaces/`), запусти `rename-workspaces`.

key: WS_RENAME_NOTHING
en: nothing to rename: this brain already uses the `workspaces` folder.
es: nada que renombrar: este brain ya usa la carpeta `workspaces`.
ru: переименовывать нечего: этот мозг уже использует папку `workspaces`.

key: WS_RENAME_MOVED
en: moved the `orgs` folder to `workspaces`.
es: se movió la carpeta `orgs` a `workspaces`.
ru: папка `orgs` перенесена в `workspaces`.

key: WS_RENAME_REWROTE
en: rewrote the `orgs` prefix to `workspaces` in:
es: se reescribió el prefijo `orgs` por `workspaces` en:
ru: префикс `orgs` заменён на `workspaces` в:

key: WS_RENAME_LEFTOVER
en: still carrying the `orgs` prefix — left untouched, review by hand:
es: todavía tienen el prefijo `orgs` — quedaron sin tocar, para revisar a mano:
ru: всё ещё с префиксом `orgs` — не тронуто, проверь вручную:

key: WS_RENAME_NONE_LEFT
en: no other file carries the `orgs` prefix.
es: ningún otro archivo tiene el prefijo `orgs`.
ru: больше ни в одном файле нет префикса `orgs`.

key: HEADS_RENAME_NOTHING
en: nothing to rename: every node of this brain already keeps its head in `README.md`.
es: nada que renombrar: todos los nodos de este brain ya tienen su cabeza en `README.md`.
ru: переименовывать нечего: каждый узел этого мозга уже хранит голову в `README.md`.

key: HEADS_RENAME_BOTH
en: something is already sitting where a file would move — nothing was touched, not one file; keep one of each pair before running this command again:
es: ya hay algo donde un archivo tendría que moverse — no se tocó nada, ni un archivo; dejá uno de cada par antes de volver a correr este comando:
ru: там, куда должен переехать файл, уже что-то есть — ничего не тронуто, ни один файл; оставь по одному из каждой пары и запусти команду снова:

key: HEADS_RENAME_UNKNOWN
en: this brain's tree (`tree.md`) declares no head at all — there is nothing this command can recognize as a node, and it will not guess: fix the tree before running it again.
es: el árbol (`tree.md`) de este brain no declara ninguna cabeza — no hay nada que este comando pueda reconocer como nodo, y no lo adivina: arreglá el árbol antes de volver a correrlo.
ru: дерево этого мозга (`tree.md`) не указывает ни одной головы — команде не на что опереться как на узел, а угадывать она не будет: исправь дерево и запусти снова.

key: HEADS_RENAME_MOVED
en: heads moved into their node's folder:
es: cabezas movidas adentro de la carpeta de su nodo:
ru: головы перенесены в папки своих узлов:

key: HEADS_RENAME_RESEARCH
en: dated documents moved from `context/` to `research/`:
es: documentos fechados movidos de `context/` a `research/`:
ru: документы с датой перенесены из `context/` в `research/`:

key: HEADS_RENAME_REWROTE
en: rewrote the head paths in:
es: se reescribieron las rutas de cabeza en:
ru: пути к головам переписаны в:

key: HEADS_RENAME_LEFTOVER
en: still name a head in the previous shape — left untouched, review by hand:
es: todavía nombran una cabeza en la forma anterior — quedaron sin tocar, para revisar a mano:
ru: всё ещё ссылаются на голову в старом виде — не тронуто, проверь вручную:

key: HEADS_RENAME_NONE_LEFT
en: no other file names a head in the previous shape.
es: ningún otro archivo nombra una cabeza en la forma anterior.
ru: больше ни один файл не ссылается на голову в старом виде.

key: SUPERSEDE_WROTE
en: %s now declares that it was replaced by %s.
es: %s ahora declara que fue reemplazado por %s.
ru: %s теперь указывает, что его заменил %s.

key: SUPERSEDE_ALREADY
en: %s already declared that it was replaced by %s — nothing to write.
es: %s ya declaraba que fue reemplazado por %s — no hay nada que escribir.
ru: %s уже указывал, что его заменил %s — записывать нечего.

key: SUPERSEDE_NO_FILE
en: no such file in this brain: %s
es: no existe ese archivo en este brain: %s
ru: в этом мозге нет такого файла: %s

key: SUPERSEDE_SELF
en: a file cannot declare that it replaced itself.
es: un archivo no puede declarar que se reemplazó a sí mismo.
ru: файл не может заменить сам себя.

key: SUPERSEDE_WOULD_CYCLE
en: %s already leads back to %s — the mark would close a cycle, and whoever follows it never gets out.
es: %s ya vuelve a %s — la marca cerraría un ciclo, y quien la siga no sale nunca.
ru: %s уже ведёт обратно к %s — метка замкнёт круг, и тот, кто по ней пойдёт, никогда не выйдет.

key: SUPERSEDE_UNREADABLE
en: %s has a frontmatter that cannot be read (%s) — nothing was written; fix the file by hand first.
es: %s tiene un frontmatter que no se puede leer (%s) — no se escribió nada; arreglá el archivo a mano primero.
ru: у %s нечитаемый frontmatter (%s) — ничего не записано; сначала исправь файл вручную.

key: SUPERSEDE_DANGLING
en: declares that %s replaced it, and that file is not there.
es: declara que lo reemplazó %s, y ese archivo no está.
ru: указывает, что его заменил %s, а такого файла нет.

key: SUPERSEDE_CYCLE
en: declares that %s replaced it, and following that chain comes back here.
es: declara que lo reemplazó %s, y siguiendo esa cadena se vuelve acá.
ru: указывает, что его заменил %s, и эта цепочка возвращается сюда.

key: SUPERSEDE_OPEN_HEAD
en: was replaced and its status is still `%s` — a head that was replaced is not open work.
es: fue reemplazada y su estado sigue siendo `%s` — una cabeza reemplazada no es trabajo abierto.
ru: заменён, а его статус всё ещё `%s` — заменённая голова не может быть открытой работой.

key: SUPERSEDE_NO_TREE
en: this brain has no `tree.md` that can be read (%s) — nothing was audited and nothing was written.
es: este brain no tiene un `tree.md` que se pueda leer (%s) — no se auditó ni se escribió nada.
ru: в этом мозге нет читаемого `tree.md` (%s) — ничего не проверено и ничего не записано.

key: SUPERSEDE_NOT_MD
en: %s is not a `.md` document — this mark only goes on documents of the brain.
es: %s no es un documento `.md` — esta marca solo va sobre documentos del brain.
ru: %s — не документ `.md`: эта метка ставится только на документы мозга.

key: SUPERSEDE_NOT_IN_TREE
en: no line of `tree.md` reaches %s — the tree does not govern that file, and the audit would never see the mark.
es: ninguna línea de `tree.md` alcanza %s — el árbol no gobierna ese archivo, y la auditoría nunca vería la marca.
ru: ни одна строка `tree.md` не доходит до %s — дерево не управляет этим файлом, и проверка никогда не увидит метку.

key: SUPERSEDE_IS_LINK
en: %s is a symbolic link — mark the file it points at, by its own path inside the brain.
es: %s es un enlace simbólico — marcá el archivo al que apunta, por su propia ruta adentro del brain.
ru: %s — символическая ссылка: отметь файл, на который она указывает, по его собственному пути внутри мозга.

key: SUPERSEDE_OUT_OF_BRAIN
en: %s resolves outside the brain — every path of this mark is a path of this brain.
es: %s resuelve afuera del brain — toda ruta de esta marca es una ruta de este brain.
ru: %s ведёт за пределы мозга — все пути этой метки должны быть путями этого мозга.

key: SUPERSEDE_WRITE_FAILED
en: %s could not be written (permissions, or no space) — nothing changed.
es: no se pudo escribir %s (permisos, o falta de espacio) — no cambió nada.
ru: не удалось записать %s (права доступа или нет места) — ничего не изменилось.

key: SUPERSEDE_NOT_FRONTMATTER
en: %s opens with a `---` that is not a frontmatter block — nothing was written; the key would land in the middle of the body.
es: %s abre con un `---` que no es un bloque de frontmatter — no se escribió nada; la clave caería en el medio del cuerpo.
ru: %s начинается с `---`, который не является блоком frontmatter — ничего не записано; ключ попал бы в середину текста.

key: SUPERSEDE_CHAIN_TOO_LONG
en: the chain that starts at %s is longer than %s links — whether it closes a cycle is undecided, and nothing was written.
es: la cadena que arranca en %s tiene más de %s eslabones — si cierra un ciclo queda sin decidir, y no se escribió nada.
ru: цепочка от %s длиннее %s звеньев — замыкает ли она круг, неизвестно, ничего не записано.

key: SUPERSEDE_CHAIN_UNDECIDED
en: declares that %s replaced it, and the chain from there is longer than %s links — whether it closes a cycle is undecided.
es: declara que lo reemplazó %s, y la cadena desde ahí tiene más de %s eslabones — si cierra un ciclo queda sin decidir.
ru: указывает, что его заменил %s, а цепочка оттуда длиннее %s звеньев — замыкает ли она круг, неизвестно.

key: SUPERSEDE_UNREADABLE_MARK
en: carries a `superseded_by:` inside a frontmatter that cannot be read (%s) — no reader of the system sees that mark.
es: lleva un `superseded_by:` adentro de un frontmatter que no se puede leer (%s) — ningún lector del sistema ve esa marca.
ru: содержит `superseded_by:` внутри нечитаемого frontmatter (%s) — эту метку не видит ни один читатель системы.

key: SUPERSEDE_HEAD_CLOSED
en: %s was the head of open work: its status went from `active` to `closed`.
es: %s era la cabeza de un trabajo abierto: su estado pasó de `active` a `closed`.
ru: %s был головой открытой работы: его статус сменился с `active` на `closed`.

key: SUPERSEDE_HEAD_ONGOING
en: %s is permanent work (`status: ongoing`) and stays open — replacing a document does not end standing work.
es: %s es trabajo permanente (`status: ongoing`) y queda abierta — reemplazar un documento no termina un trabajo que no termina.
ru: %s — постоянная работа (`status: ongoing`) и остаётся открытой: замена документа не завершает постоянную работу.

key: SUPERSEDE_NO_REASON
en: no reason recorded
es: sin motivo anotado
ru: причина не указана

key: SUPERSEDE_HEAD_BLOCKED
en: %s is blocked (%s) and stays open — closing it would drop what it is waiting for without anyone reading it.
es: %s está bloqueada (%s) y queda abierta — cerrarla soltaría lo que está esperando sin que nadie lo lea.
ru: %s заблокирован (%s) и остаётся открытым — если закрыть, то, чего он ждёт, пропадёт, и никто этого не прочитает.

key: SUPERSEDE_HEAD_DEPENDED_ON
en: %s stays open — %s depends on it, and a closed dependency reads as satisfied; re-point that one at %s first.
es: %s queda abierta — %s depende de ella, y una dependencia cerrada se lee como satisfecha; apuntá esa otra a %s primero.
ru: %s остаётся открытым — от него зависит %s, а закрытая зависимость читается как выполненная; сначала переназначь ту на %s.

key: SUPERSEDE_HEAD_NO_STATUS
en: %s has no `status:` of its own and stays as it is — this command does not invent one.
es: %s no tiene `status:` propio y queda como está — este comando no le inventa uno.
ru: у %s нет своего `status:`, он остаётся как есть — эта команда статус не придумывает.

key: SUPERSEDE_HEAD_UNKNOWN_STATUS
en: %s carries a status outside the vocabulary (`%s`) and stays as it is — it is declared, never interpreted.
es: %s lleva un estado fuera del vocabulario (`%s`) y queda como está — se declara, nunca se interpreta.
ru: у %s статус вне словаря (`%s`), он остаётся как есть — статус фиксируется, но не толкуется.

key: SUPERSEDE_HEAD_PENDING
en: the mark is written; the head above needs your decision.
es: la marca quedó escrita; la cabeza de arriba necesita tu decisión.
ru: метка записана; голова выше ждёт твоего решения.

key: SUPERSEDE_CHECK_CLEAN
en: every `superseded_by:` of this brain points at a file that is there, with no cycle.
es: todos los `superseded_by:` de este brain apuntan a un archivo que está, y sin ciclos.
ru: каждый `superseded_by:` в этом мозге указывает на существующий файл, кругов нет.

key: SESSION_ABOUT
en: about %s
es: sobre %s
ru: про %s

key: SESSION_CHECK_ABOUT_BROKEN
en: %s — `about: %s` %s; the link is not followed.
es: %s — `about: %s` %s; el vínculo no se sigue.
ru: %s — `about: %s` %s; по ссылке не переходим.

key: ABOUT_NOT_A_HEAD
en: is not a head that a `glob:` line of the tree reaches
es: no es una cabeza que alcance una línea `glob:` del árbol
ru: — не голова, до которой доходит строка `glob:` дерева

key: ABOUT_NOT_RELATIVE
en: is not a path relative to the brain
es: no es una ruta relativa al brain
ru: — не путь относительно мозга

key: ABOUT_IS_A_LIST
en: names more than one path without the list form — write `[<path>, <path>]` on one line
es: nombra más de una ruta sin la forma de lista — se escribe `[<ruta>, <ruta>]` en una línea
ru: называет больше одного пути без формы списка — напиши `[<путь>, <путь>]` в одну строку

key: FOCUS_NOT_A_HEAD
en: %s is not a head that a `glob:` line of the tree reaches: there is nothing to focus on there.
es: %s no es una cabeza que alcance una línea `glob:` del árbol: no hay foco que abrir ahí.
ru: %s — не голова, до которой доходит строка `glob:` дерева: здесь не на чем сосредоточиться.

key: FOCUS_ABOUT_UNRESOLVED
en: about-unresolved: %s · %s
es: about-unresolved: %s · %s
ru: about-unresolved: %s · %s

key: FOCUS_UNREADABLE_HEAD
en: about-unresolved: the frontmatter of the head could not be read (%s)
es: about-unresolved: no se pudo leer el frontmatter de la cabeza (%s)
ru: about-unresolved: не удалось прочитать frontmatter головы (%s)

key: ABOUT_SELF
en: names the head it is written on
es: nombra la misma cabeza en la que está escrito
ru: указывает на ту же голову, в которой написано

key: ABOUT_IS_A_LINK
en: is a symbolic link, and a link is never followed
es: es un enlace simbólico, y un enlace nunca se sigue
ru: — символическая ссылка, а по ссылкам не переходим

key: ABOUT_OUT_OF_BRAIN
en: resolves outside the brain
es: resuelve fuera del brain
ru: ведёт за пределы мозга

key: ABOUT_TARGET_IS_INITIATIVE
en: points at another initiative — there is no chain
es: apunta a otra iniciativa — no hay cadena
ru: указывает на другую инициативу — цепочек не бывает

key: ABOUT_TARGET_NOT_ENTITY
en: does not point at an entity (a product, an account, a channel, a course)
es: no apunta a una entidad (un producto, una cuenta, un canal, un curso)
ru: указывает не на сущность (продукт, аккаунт, канал, курс)

key: ABOUT_TARGET_OTHER_WORKSPACE
en: points at an entity of another workspace
es: apunta a una entidad de otro workspace
ru: указывает на сущность другого пространства

key: RECALL_NO_RESULTS
en: no results
es: sin resultados
ru: ничего не найдено

key: ARCHIVE_REFUSED
en: %s — %s
es: %s — %s
ru: %s — %s

key: ARCHIVE_NOT_RELATIVE
en: is not a path relative to the brain
es: no es una ruta relativa al brain
ru: — не путь относительно мозга

key: ARCHIVE_NOT_MD
en: is not a `.md`, and this command only moves documents of the brain
es: no es un `.md`, y este comando solo mueve documentos del brain
ru: — не `.md`, а эта команда переносит только документы мозга

key: ARCHIVE_OUT_OF_BRAIN
en: resolves outside the brain
es: resuelve fuera del brain
ru: ведёт за пределы мозга

key: ARCHIVE_IS_A_LINK
en: is a symbolic link, and a link is never followed
es: es un enlace simbólico, y un enlace nunca se sigue
ru: — символическая ссылка, а по ссылкам не переходим

key: ARCHIVE_NOT_THERE
en: is not there
es: no está
ru: не существует

key: ARCHIVE_NOT_IN_TREE
en: no line of `tree.md` reaches it
es: ninguna línea de `tree.md` lo alcanza
ru: до него не доходит ни одна строка `tree.md`

key: ARCHIVE_TWICE
en: was named twice in the same batch
es: se nombró dos veces en el mismo lote
ru: указан дважды в одном пакете

key: ARCHIVE_NOT_IN_A_NODE
en: does not live in a folder of a node, so there is no `archive/` next to it
es: no vive en una carpeta de un nodo, así que no hay `archive/` al lado
ru: лежит не в папке узла, поэтому рядом нет `archive/`

key: ARCHIVE_ALREADY
en: is already archived
es: ya está archivado
ru: уже в архиве

key: ARCHIVE_NOT_ARCHIVED
en: is not archived, so there is nothing to bring back
es: no está archivado, así que no hay nada que traer de vuelta
ru: не в архиве, возвращать нечего

key: ARCHIVE_DEST_TAKEN
en: %s already exists, and choosing which of the two wins is not this command's call
es: %s ya existe, y elegir cuál de los dos gana no es de este comando
ru: %s уже существует, а выбирать, какой из двух оставить, — не дело этой команды

key: ARCHIVE_DEST_NOT_ARCHIVE
en: no `archive:` line of the tree reaches %s, and an archived file the tree does not reach is invisible to the audit
es: ninguna línea `archive:` del árbol alcanza %s, y un archivo archivado que el árbol no alcanza es invisible para la auditoría
ru: ни одна строка `archive:` дерева не доходит до %s, а архивный файл вне дерева не видит проверка

key: ARCHIVE_DEST_NOT_CONTENT
en: no `content:` line of the tree reaches %s
es: ninguna línea `content:` del árbol alcanza %s
ru: ни одна строка `content:` дерева не доходит до %s

key: ARCHIVE_NOTHING_MOVED
en: nothing was moved: the batch is checked whole before the first move.
es: no se movió nada: el lote se chequea entero antes del primer movimiento.
ru: ничего не перенесено: пакет проверяется целиком до первого переноса.

key: ARCHIVE_NOTHING_TO_DO
en: nothing to do.
es: nada que hacer.
ru: делать нечего.

key: ARCHIVE_ARCHIVED
en: archived:
es: archivados:
ru: в архиве:

key: ARCHIVE_UNARCHIVED
en: brought back:
es: traídos de vuelta:
ru: возвращено:

key: ARCHIVE_REWROTE
en: references rewritten:
es: referencias reescritas:
ru: ссылки переписаны:

key: ARCHIVE_REWRITE_FAILED
en: %s — the reference could not be rewritten; it still names the old path.
es: %s — no se pudo reescribir la referencia; sigue nombrando la ruta vieja.
ru: %s — не удалось переписать ссылку; она всё ещё указывает на старый путь.

key: ARCHIVE_STOPPED
en: the batch stopped here; these were not moved, and re-running the same command finishes it:
es: el lote se cortó acá; estos no se movieron, y volver a correr el mismo comando lo termina:
ru: пакет остановился здесь; эти файлы не перенесены, повторный запуск той же команды закончит работу:

key: ARCHIVE_STALE_ROW
en: %s — replaced by %s, and still outside `archive/`
es: %s — reemplazado por %s, y todavía fuera de `archive/`
ru: %s — заменён на %s и всё ещё вне `archive/`

key: ARCHIVE_STALE_TOTAL
en: %s documents the brain already declared out of date are still loaded. `archive` moves them.
es: %s documentos que el brain ya declaró fuera de vigencia se siguen cargando. `archive` los mueve.
ru: документов, которые мозг уже отметил устаревшими, всё ещё загружается: %s. `archive` их перенесёт.

key: ARCHIVE_STALE_NONE
en: nothing the brain declared out of date is outside `archive/`.
es: nada de lo que el brain declaró fuera de vigencia quedó fuera de `archive/`.
ru: всё, что мозг отметил устаревшим, уже в `archive/`.

key: INDEX_WARNING_TITLE
en: > [!WARNING] Generated file
es: > [!WARNING] Archivo generado automáticamente
ru: > [!WARNING] Сгенерированный файл

key: INDEX_WARNING_NOT_SAVED
en: > Changes to this file are not saved. It is regenerated at the start of every session.
es: > Los cambios en este archivo no se guardan, porque se regenera al inicio de cada sesión.
ru: > Изменения в этом файле не сохраняются. Он создаётся заново в начале каждой сессии.

key: INDEX_SOURCE_NODE
en: > This list comes from the `about:` of what is about this node and from its own folders. Make changes there.
es: > Esta lista sale del `about:` de lo que trata de este nodo y de sus propias carpetas. Los cambios se hacen ahí.
ru: > Этот список собран из `about:` того, что относится к этому узлу, и из его собственных папок. Изменения вноси там.

key: INDEX_SOURCE_DECISIONS
en: > This list comes from the decision files in this folder, one per decision. Make changes there.
es: > Esta lista sale de los archivos de decisión de esta carpeta, uno por decisión. Los cambios se hacen ahí.
ru: > Этот список собран из файлов решений в этой папке, по одному на решение. Изменения вноси там.

key: INDEX_SOURCE_LEARNINGS
en: > This list comes from the learning files in this folder, one per learning. Make changes there.
es: > Esta lista sale de los archivos de aprendizaje de esta carpeta, uno por aprendizaje. Los cambios se hacen ahí.
ru: > Этот список собран из файлов выводов в этой папке, по одному на вывод. Изменения вноси там.

key: INDEX_NODE_TITLE
en: 🗺️ Index of %s
es: 🗺️ Índice de %s
ru: 🗺️ Оглавление: %s

key: INDEX_NODE_DESC_PRODUCT
en: The initiatives of this product with their open tasks, and its decisions, learnings and documents.
es: Las iniciativas de este producto con sus tareas, y sus decisiones, aprendizajes y documentos.
ru: Инициативы этого продукта с открытыми задачами, его решения, выводы и документы.

key: INDEX_NODE_DESC_COURSE
en: The initiatives of this course with their open tasks, and its decisions, learnings and documents.
es: Las iniciativas de este curso con sus tareas, y sus decisiones, aprendizajes y documentos.
ru: Инициативы этого курса с открытыми задачами, его решения, выводы и документы.

key: INDEX_NODE_DESC_CHANNEL
en: The initiatives of this channel with their open tasks, and its decisions, learnings and documents.
es: Las iniciativas de este canal con sus tareas, y sus decisiones, aprendizajes y documentos.
ru: Инициативы этого канала с открытыми задачами, его решения, выводы и документы.

key: INDEX_NODE_DESC_ACCOUNT
en: The initiatives of this account with their open tasks, and its decisions, learnings and documents.
es: Las iniciativas de esta cuenta con sus tareas, y sus decisiones, aprendizajes y documentos.
ru: Инициативы этого аккаунта с открытыми задачами, его решения, выводы и документы.

key: INDEX_NODE_DESC_NODE
en: The initiatives of this node with their open tasks, and its decisions, learnings and documents.
es: Las iniciativas de este nodo con sus tareas, y sus decisiones, aprendizajes y documentos.
ru: Инициативы этого узла с открытыми задачами, его решения, выводы и документы.

key: INDEX_DECISIONS_TITLE
en: ⚖️ Decisions of %s
es: ⚖️ Decisiones de %s
ru: ⚖️ Решения: %s

key: INDEX_DECISIONS_DESC
en: Every decision of this workspace, newest first, with a link to each one.
es: Todas las decisiones de este espacio de trabajo, de la más nueva a la más vieja, con un enlace a cada una.
ru: Все решения этого пространства, сначала новые, со ссылкой на каждое.

key: INDEX_LEARNINGS_TITLE
en: 💡 Learnings of %s
es: 💡 Aprendizajes de %s
ru: 💡 Выводы: %s

key: INDEX_LEARNINGS_DESC
en: Every learning of this workspace, newest first, with a link to each one.
es: Todos los aprendizajes de este espacio de trabajo, del más nuevo al más viejo, con un enlace a cada uno.
ru: Все выводы этого пространства, сначала новые, со ссылкой на каждый.

key: INDEX_INITIATIVES
en: 🚀 Initiatives
es: 🚀 Iniciativas
ru: 🚀 Инициативы

key: INDEX_INITIATIVES_OPEN
en: In progress
es: En curso
ru: В работе

key: INDEX_INITIATIVES_CLOSED
en: Closed
es: Cerradas
ru: Закрытые

key: INDEX_COL_TASKS
en: Tasks
es: Tareas
ru: Задачи

key: INDEX_TASKS_MANY
en: %s open
es: %s abiertas
ru: открыто: %s

key: INDEX_TASKS_ONE
en: 1 open
es: 1 abierta
ru: 1 открыта

key: INDEX_TASKS_NONE
en: None open
es: Ninguna abierta
ru: Открытых нет

key: INDEX_TASKS_NO_BACKLOG
en: No tasks
es: Sin tareas
ru: Нет задач

key: INDEX_STATUS_ACTIVE
en: Active
es: Activa
ru: Активна

key: INDEX_STATUS_ONGOING
en: Ongoing
es: Permanente
ru: Постоянная

key: INDEX_STATUS_CLOSED
en: Closed
es: Cerrada
ru: Закрыта

key: INDEX_STATUS_BLOCKED
en: Blocked
es: Trabada
ru: Заблокирована

key: INDEX_HORIZON_NOW
en: Now
es: Ahora
ru: Сейчас

key: INDEX_HORIZON_NEXT
en: Next
es: Después
ru: Дальше

key: INDEX_HORIZON_LATER
en: Later
es: Más adelante
ru: Потом

key: INDEX_COL_DATE
en: Date
es: Fecha
ru: Дата

key: INDEX_COL_DECISION
en: Decision
es: Decisión
ru: Решение

key: INDEX_COL_TYPE
en: Type
es: Tipo
ru: Тип

key: INDEX_COL_WHEN_TO_READ
en: When to read it
es: Cuándo leerla
ru: Когда читать

key: INDEX_COL_LEARNING
en: Learning
es: Aprendizaje
ru: Вывод

key: INDEX_COL_DOCUMENT
en: Document
es: Documento
ru: Документ

key: INDEX_DECISIONS_KEY
en: Key
es: Clave
ru: Ключевое

key: INDEX_DECISIONS_OTHER
en: Other
es: Otras
ru: Другое

key: INDEX_TYPE_SUPERSEDED
en: Superseded
es: Reemplazada
ru: Заменено

key: INDEX_SUPERSEDED_BY_CELL
en: Superseded by
es: Reemplazada por
ru: Заменено на

key: INDEX_FOLDER_CONTEXT
en: Context
es: Contexto
ru: Контекст

key: INDEX_FOLDER_RESEARCH
en: Research
es: Investigación
ru: Исследования

key: INDEX_FOLDER_RESOURCES
en: Resources
es: Recursos
ru: Материалы

key: INDEX_COL_INITIATIVE
en: Initiative
es: Iniciativa
ru: Инициатива

key: INDEX_COL_STATUS
en: Status
es: Estado
ru: Статус

key: INDEX_COL_HORIZON
en: Horizon
es: Horizonte
ru: Горизонт

key: INDEX_DECISIONS
en: 🗂️ Decisions
es: 🗂️ Decisiones
ru: 🗂️ Решения

key: INDEX_LEARNINGS
en: 💡 Learnings
es: 💡 Aprendizajes
ru: 💡 Выводы

key: INDEX_DOCUMENTS
en: 📄 Documents
es: 📄 Documentos
ru: 📄 Документы

key: INDEX_EMPTY
en: Nothing yet.
es: Nada todavía.
ru: Пока ничего.

key: INDEX_KEY_LABEL
en: key
es: clave
ru: ключевое

key: INDEX_SUPERSEDED_LABEL
en: superseded by
es: reemplazada por
ru: заменено на

key: SESSION_CHECK_INDEX_BY_HAND
en: %s — written by hand, without `generated: true`: the index is not regenerated there
es: %s — escrito a mano, sin `generated: true`: el índice no se regenera ahí
ru: %s — написан вручную, без `generated: true`: оглавление там не пересоздаётся
# ---------------------------------------------------------------- spec 076 · delivery C (migrate-layout)
# The vocabulary of the layout migration's plan, stops and findings. The plan is what the operator reads
# before anything moves; the old-brain findings are what the startup says about a brain still on the
# old layout.

key: MIGRATE_LAYOUT_PLAN_HEAD
en: Layout migration plan: %s operations. Nothing is written until it runs with --apply.
es: Plan de migración de la forma del cerebro: %s operaciones. No se escribe nada hasta correrlo con --apply.
ru: План переноса структуры: операций — %s. Ничего не записывается, пока не запустишь с --apply.

key: MIGRATE_LAYOUT_STEP_1
en: Step 1 · the account (operator and voice)
es: Paso 1 · la cuenta (operador y voz)
ru: Шаг 1 · аккаунт (оператор и голос)

key: MIGRATE_LAYOUT_STEP_2
en: Step 2 · the session contract (AGENTS.md and .claude/CLAUDE.md)
es: Paso 2 · el reglamento de sesión (AGENTS.md y .claude/CLAUDE.md)
ru: Шаг 2 · контракт сессии (AGENTS.md и .claude/CLAUDE.md)

key: MIGRATE_LAYOUT_STEP_3
en: Step 3 · the machinery of the root goes to .system/
es: Paso 3 · la maquinaria de la raíz pasa a .system/
ru: Шаг 3 · служебные файлы корня переезжают в .system/

key: MIGRATE_LAYOUT_STEP_4
en: Step 4 · roles become skills
es: Paso 4 · los roles pasan a skills
ru: Шаг 4 · роли становятся скиллами

key: MIGRATE_LAYOUT_STEP_5
en: Step 5 · the link to the manual
es: Paso 5 · el enlace al manual
ru: Шаг 5 · ссылка на инструкцию

key: MIGRATE_LAYOUT_STEP_6
en: Step 6 · the hand-written indexes go into the files they link
es: Paso 6 · los índices escritos a mano pasan a los archivos que enlazan
ru: Шаг 6 · ручные оглавления переезжают в файлы, на которые ссылаются

key: MIGRATE_LAYOUT_STEP_7
en: Step 7 · tasks outside an initiative go to an initiative
es: Paso 7 · las tareas fuera de una iniciativa pasan a una iniciativa
ru: Шаг 7 · задачи вне инициатив переезжают в инициативу

key: MIGRATE_LAYOUT_STEP_8
en: Step 8 · the decisions of each node go to the workspace
es: Paso 8 · las decisiones de cada nodo pasan al espacio de trabajo
ru: Шаг 8 · решения каждого узла переезжают в пространство

key: MIGRATE_LAYOUT_STEP_9
en: Step 9 · resolvers become hidden files
es: Paso 9 · los resolvers pasan a archivos ocultos
ru: Шаг 9 · маршрутизаторы становятся скрытыми файлами

key: MIGRATE_LAYOUT_STEP_10
en: Step 10 · voice, glossary and material to their new folders
es: Paso 10 · voz, glosario y material a sus carpetas nuevas
ru: Шаг 10 · голос, глоссарий и материалы — в новые папки

key: MIGRATE_LAYOUT_STEP_11
en: Step 11 · links rewritten from the fixed map
es: Paso 11 · enlaces reescritos con el mapa fijo
ru: Шаг 11 · ссылки переписаны по фиксированной карте

key: MIGRATE_LAYOUT_STEP_12
en: Step 12 · the tree, last
es: Paso 12 · el árbol, al final
ru: Шаг 12 · дерево, последним

key: MIGRATE_LAYOUT_V_MOVE
en: move
es: mover
ru: перенести

key: MIGRATE_LAYOUT_V_REWRITE
en: rewrite
es: reescribir
ru: переписать

key: MIGRATE_LAYOUT_V_DELETE
en: delete
es: borrar
ru: удалить

key: MIGRATE_LAYOUT_V_CREATE
en: create
es: crear
ru: создать

key: MIGRATE_LAYOUT_V_LINK
en: link
es: enlazar
ru: связать

key: MIGRATE_LAYOUT_V_INSTALL
en: install
es: instalar
ru: установить

key: MIGRATE_LAYOUT_V_ADOPT
en: adopt
es: adoptar
ru: принять

key: MIGRATE_LAYOUT_V_UNKNOWN
en: not moved
es: sin mover
ru: не перенесено

key: MIGRATE_LAYOUT_UNKNOWN_HEAD
en: The product does not know these; they stay where they are (their links are still rewritten):
es: El producto no conoce estos; quedan donde están (sus enlaces igual se reescriben):
ru: Продукт их не знает; они остаются на месте (ссылки в них всё равно переписываются):

key: MIGRATE_LAYOUT_R_ROOT_BACKLOG
en: a backlog at the root belongs to no workspace
es: un backlog en la raíz no es de ningún espacio de trabajo
ru: бэклог в корне не относится ни к одному пространству

key: MIGRATE_LAYOUT_R_LINKED_BACKLOG
en: a link, not a backlog: its tasks are not moved
es: es un enlace, no un backlog: sus tareas no se mueven
ru: это ссылка, а не бэклог: её задачи не переносятся

key: MIGRATE_LAYOUT_R_SHARED_ROLE
en: linked by two or more roles
es: lo enlazan dos o más roles
ru: на него ссылаются две роли или больше

key: MIGRATE_LAYOUT_D_CLAUDE
en: replaced by AGENTS.md and .claude/CLAUDE.md
es: lo reemplazan AGENTS.md y .claude/CLAUDE.md
ru: заменён на AGENTS.md и .claude/CLAUDE.md

key: MIGRATE_LAYOUT_D_MANUAL
en: the link is renamed HOW-IT-WORKS.md
es: el enlace pasa a llamarse HOW-IT-WORKS.md
ru: ссылка переименована в HOW-IT-WORKS.md

key: MIGRATE_LAYOUT_D_INDEX
en: the generated index replaces it
es: lo reemplaza el índice generado
ru: его заменяет сгенерированное оглавление

key: MIGRATE_LAYOUT_D_BACKLOG
en: its tasks are now in an initiative
es: sus tareas ya están en una iniciativa
ru: его задачи теперь в инициативе

key: MIGRATE_LAYOUT_D_RESOLVER
en: no rows
es: sin filas
ru: строк нет

key: MIGRATE_LAYOUT_N_LINKS
en: links: %s
es: enlaces: %s
ru: ссылки: %s

key: MIGRATE_LAYOUT_N_TREE
en: %s lines out, %s lines in
es: %s líneas salen, %s líneas entran
ru: убрано строк: %s, добавлено: %s

key: MIGRATE_LAYOUT_STOPPED
en: stopped, nothing more was written:
es: frenó, no se escribió nada más:
ru: остановлено, больше ничего не записано:

key: MIGRATE_LAYOUT_WOULD_STOP
en: With --apply this would stop (nothing written):
es: Con --apply esto frenaría (no se escribe nada):
ru: С --apply здесь была бы остановка (ничего не записано):

key: MIGRATE_LAYOUT_NOTHING
en: Nothing to migrate: this brain already has the new layout.
es: Nada para migrar: este cerebro ya tiene la forma nueva.
ru: Переносить нечего: у этого мозга уже новая структура.

key: MIGRATE_LAYOUT_HINT
en: To run exactly this plan: migrate-layout.sh --brain <dir> --apply
es: Para correr exactamente este plan: migrate-layout.sh --brain <dir> --apply
ru: Чтобы выполнить именно этот план: migrate-layout.sh --brain <папка> --apply

key: MIGRATE_LAYOUT_RESUME
en: Resuming the migration in progress (%s of %s operations already done).
es: Retomando la migración en curso (%s de %s operaciones ya hechas).
ru: Продолжаю начатый перенос (выполнено %s из %s операций).

key: MIGRATE_LAYOUT_RESUME_PENDING
en: A migration is in progress (%s of %s operations done). Run it with --apply to resume. Left to do:
es: Hay una migración en curso (%s de %s operaciones hechas). Correla con --apply para retomarla. Falta:
ru: Перенос не закончен (выполнено %s из %s операций). Запусти с --apply, чтобы продолжить. Осталось:

key: MIGRATE_LAYOUT_DONE
en: Migration done: %s operations. Nothing was committed: review it with git status.
es: Migración hecha: %s operaciones. No se commiteó nada: revisala con git status.
ru: Перенос готов: операций — %s. Ничего не закоммичено: проверь через git status.

key: MIGRATE_LAYOUT_B_DIRTY
en: the git tree has uncommitted changes (%s): commit or stash them first
es: el árbol de git tiene cambios sin commitear (%s): commitealos o guardalos antes
ru: в git есть незакоммиченные изменения (%s): сначала закоммить или убери их в stash

key: MIGRATE_LAYOUT_B_EXISTS
en: %s already exists with other content (it is the destination of %s)
es: %s ya existe con otro contenido (es el destino de %s)
ru: %s уже существует с другим содержимым (туда должен переехать %s)

key: MIGRATE_LAYOUT_B_SAME_DEST
en: %s and %s go to the same destination: %s
es: %s y %s van al mismo destino: %s
ru: %s и %s переезжают в одно и то же место: %s

key: MIGRATE_LAYOUT_B_NO_OPERATOR
en: a rules file of another product needs adopting, and account/operator.md does not exist: run the bootstrap first
es: hay que adoptar un reglamento de otro producto y account/operator.md no existe: correr primero el bootstrap
ru: нужно принять файл правил другого продукта, а account/operator.md нет: сначала запусти установку мозга

key: MIGRATE_LAYOUT_B_NOT_A_FILE
en: %s is not a readable file: it cannot be adopted
es: %s no es un archivo legible: no se puede adoptar
ru: %s — не читаемый файл: его нельзя принять

key: MIGRATE_LAYOUT_B_ROLE_CYCLE
en: %s is linked in a loop or from a role that stays: it cannot be placed
es: %s está enlazado en un ciclo o desde un rol que se queda: no se puede ubicar
ru: %s связан по кругу или из роли, которая остаётся: его некуда поместить

key: MIGRATE_LAYOUT_B_FM
en: %s has a frontmatter that cannot be read
es: %s tiene un frontmatter que no se puede leer
ru: у %s нечитаемый frontmatter

key: MIGRATE_LAYOUT_B_INDEX_LINE
en: %s line %s cannot be read, its data would be lost: %s
es: %s línea %s no se puede leer, se perdería su dato: %s
ru: %s, строка %s не читается, её данные потеряются: %s

key: MIGRATE_LAYOUT_B_INDEX_DISAGREE
en: two index lines give %s different values for %s
es: dos líneas de índice dan a %s valores distintos para %s
ru: две строки оглавления дают %s разные значения для %s

key: MIGRATE_LAYOUT_WARN_HEAD
en: Warnings (they do not stop the migration):
es: Avisos (no frenan la migración):
ru: Предупреждения (перенос они не останавливают):

key: MIGRATE_LAYOUT_W_DUP_ID
en: the task id %s was already used by more than one task (%s): both keep it, nothing is renumbered
es: el id de tarea %s ya lo usaba más de una tarea (%s): las dos lo conservan, no se renumera nada
ru: id задачи %s уже был у нескольких задач (%s): обе его сохраняют, нумерация не меняется

key: MIGRATE_LAYOUT_B_DUP_CREATED
en: the task id %s would appear %d time(s) before and %d after: a task would be copied
es: el id de tarea %s aparecería %d vez/veces antes y %d después: se copiaría una tarea
ru: id задачи %s встретился бы %d раз(а) до и %d после: задача бы скопировалась

key: MIGRATE_LAYOUT_B_INI_TWO
en: %s has two candidate permanent initiatives (%s)
es: %s tiene dos iniciativas permanentes candidatas (%s)
ru: у %s две подходящие постоянные инициативы (%s)

key: MIGRATE_LAYOUT_B_INI_TAKEN
en: the initiative slug %s is taken by another initiative (needed for %s)
es: el slug de iniciativa %s lo ocupa otra iniciativa (hacía falta para %s)
ru: имя инициативы %s занято другой инициативой (нужно для %s)

key: MIGRATE_LAYOUT_B_TASK_LOST
en: the task would not arrive whole: %s
es: la tarea no llegaría entera: %s
ru: задача не дошла бы целиком: %s

key: MIGRATE_LAYOUT_B_NO_TREE
en: the brain has no tree.md to migrate
es: el cerebro no tiene tree.md para migrar
ru: у мозга нет tree.md для переноса

key: MIGRATE_LAYOUT_B_FOREIGN
en: changed outside the plan: %s
es: cambió fuera del plan: %s
ru: изменено вне плана: %s

key: MIGRATE_LAYOUT_B_OP_FAILED
en: %s could not be done: %s
es: %s no se pudo hacer: %s
ru: не удалось выполнить %s: %s

key: TASKS_TO_SORT_TITLE
en: Tasks to sort
es: Tareas por ordenar
ru: Задачи на разбор

key: CAPTURE_CREATE_QUESTION
en: I am going to create the initiative "%s" to keep the tasks of %s. Shall I create it?
es: Voy a crear la iniciativa «%s» para guardar las tareas de %s. ¿La creo?
ru: Я создам инициативу «%s», чтобы хранить задачи %s. Создать?
key: SESSION_OLD_BRAIN_OPERATOR
en: %s is at the root: this brain has the old layout. Run migrate-layout to bring it to the new one; until then it runs degraded.
es: %s está en la raíz: este cerebro tiene la forma vieja. Corré migrate-layout para llevarlo a la nueva; hasta entonces funciona degradado.
ru: %s лежит в корне: у этого мозга старая структура. Запусти migrate-layout, чтобы перейти на новую; до этого он работает с ограничениями.

key: SESSION_OLD_BRAIN_BACKLOG
en: %s is a backlog outside any initiative: this brain has the old layout. Run migrate-layout to move its tasks into initiatives.
es: %s es un backlog fuera de una iniciativa: este cerebro tiene la forma vieja. Corré migrate-layout para pasar sus tareas a iniciativas.
ru: %s — бэклог вне инициатив: у этого мозга старая структура. Запусти migrate-layout, чтобы перенести его задачи в инициативы.

key: SESSION_OLD_BRAIN_CONTRACT
en: %s is at the root: this brain has the old layout. Run migrate-layout to move the contract to AGENTS.md and .claude/CLAUDE.md.
es: %s está en la raíz: este cerebro tiene la forma vieja. Corré migrate-layout para pasar el reglamento a AGENTS.md y .claude/CLAUDE.md.
ru: %s лежит в корне: у этого мозга старая структура. Запусти migrate-layout, чтобы перенести контракт в AGENTS.md и .claude/CLAUDE.md.

key: MIGRATE_LAYOUT_D_ADOPT
en: the rules of the foreign contract are appended
es: se agregan las reglas del reglamento ajeno
ru: правила чужого контракта дописываются

key: MIGRATE_LAYOUT_D_ADOPTED
en: its text is now in account/operator.md
es: su texto ya está en account/operator.md
ru: его текст теперь в account/operator.md

key: MIGRATE_LAYOUT_D_RELINK
en: its target moved: the link is recomputed
es: su destino se movió: el enlace se recalcula
ru: то, на что он указывал, переехало: ссылка пересчитывается

key: MIGRATE_LAYOUT_B_ANCESTOR
en: %s is a link or a file where a folder is needed (it would be written through it for %s)
es: %s es un enlace o un archivo donde hace falta una carpeta (se escribiría a través de él para %s)
ru: %s — ссылка или файл там, где нужна папка (через него пришлось бы писать для %s)

key: ORCHESTRATOR_ACTIVATE_QUESTION
en: I am going to set up a session that hands work out to the others and remembers which one carries each topic. Nothing new will show up in your folders. Shall I set it up?
es: Voy a preparar una sesión que reparte el trabajo entre las demás y recuerda cuál lleva cada tema. No va a aparecer nada nuevo en tus carpetas. ¿La preparo?
ru: Я настрою сессию, которая раздаёт работу остальным и помнит, какая из них ведёт какую тему. В твоих папках ничего нового не появится. Настроить?

key: ORCHESTRATOR_ACTIVE_ALREADY
en: The orchestrator is already on in this brain. Nothing was changed.
es: La orquestadora ya está activa en este cerebro. No se cambió nada.
ru: Оркестратор в этом мозге уже включён. Ничего не изменено.

key: ORCHESTRATOR_CREATED
en: The orchestrator is on. Nothing new shows up in your folders.
es: La orquestadora quedó activa. No aparece nada nuevo en tus carpetas.
ru: Оркестратор включён. В твоих папках ничего нового не появилось.

key: ORCHESTRATOR_MODE_DESKTOP
en: You are in the desktop app: I can open one session per topic, send work to each one, and see how much context each one is using.
es: Estás en la app de escritorio: puedo abrir una sesión por tema, mandarle trabajo a cada una y ver cuánto contexto usa cada una.
ru: Ты в десктопном приложении: я могу открыть по сессии на каждую тему, отправлять работу в каждую и видеть, сколько контекста она использует.

key: ORCHESTRATOR_MODE_TERMINAL
en: You are in the terminal: I can hand work out, but I cannot open new sessions or see how much context each one is using.
es: Estás en la terminal: puedo repartir trabajo, pero no abrir sesiones nuevas ni ver cuánto contexto tiene cada una.
ru: Ты в терминале: я могу раздавать работу, но не могу открывать новые сессии и видеть, сколько контекста использует каждая.

key: ORCHESTRATOR_SESSION_NAME
en: 🏠 Orchestrator
es: 🏠 Orquestadora
ru: 🏠 Оркестратор

key: SUPERSEDE_CALLOUT
en: This file was replaced by %s
es: Este archivo fue reemplazado por %s
ru: Этот файл заменён на %s

key: SUPERSEDE_UNMARKED
en: supersede: %s no longer carries the mark; its callout is gone and the rest of the file is as it was
es: supersede: %s ya no lleva la marca; su recuadro se fue y el resto del archivo quedó como estaba
ru: supersede: у %s больше нет метки; плашка убрана, остальной файл как был

key: SUPERSEDE_NOT_MARKED
en: supersede: %s carries no mark; nothing changed
es: supersede: %s no lleva marca; no se cambió nada
ru: supersede: у %s нет метки; ничего не изменилось
